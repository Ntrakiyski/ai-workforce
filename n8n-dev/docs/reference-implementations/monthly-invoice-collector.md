# Reference implementation — monthly invoice collector

**Status:** VERIFIED_RUNTIME on one self-hosted n8n 3.0.0 instance (Docker, queue mode, external task runners). Sanitized: no instance URL, credential IDs, mailbox addresses, document contents or execution payloads are included.

**Evidence ID:** `E-INVOICE-001`. Local execution IDs and raw traces are retained by the owner and are not committed; they are local references, not public CI proof.

## The business outcome

Once a month, collect the previous month's PDF invoices and receipts from two mailboxes, decide which documents belong to the company, extract their key accounting fields, and deliver two reports:

- company documents to the business mailbox, with the accountant in copy;
- everything else to the personal mailbox.

Operator-visible behavior:

~~~mermaid
flowchart LR
  T["1st of month"] --> S["Search previous month<br/>PDF attachments only"]
  S --> O["Read each document (OCR)"]
  O --> C{"Mentions the company<br/>name or VAT ID?"}
  C -->|Yes / unreadable| B["Company report<br/>+ accountant CC"]
  C -->|No| P["Personal report"]
~~~

The report email lists each attachment with type, invoice number, date, counterparty, description, net, VAT, total and currency, and states which side of the invoice the company is on (buyer or seller).

## Pipeline

| Stage | n8n node | Notes |
|---|---|---|
| Trigger (monthly) | Schedule Trigger | Cron `0 8 1 * *`, workflow timezone Europe/Sofia |
| Trigger (test) | Manual Trigger | Feeds a Set node with an explicit start/end window |
| Window → query | Code | Converts the window to Gmail date syntax and one query string |
| Fetch | Gmail ×2 (OAuth2) | `getAll`, `returnAll`, `simple: false`, `downloadAttachments: true` |
| Combine | Merge (append) | Both mailboxes in one stream |
| Binary → base64 | Code | `helpers.getBinaryDataBuffer()`; caps the text sent downstream |
| OCR | HTTP Request → LiteLLM MCP | `ocria` `parse_document`, stateless JSON-RPC over SSE |
| Classify | Code | Company identity match; flags password-protected files |
| Field extraction | HTTP Request → LiteLLM chat completions | JSON mode, bounded prompt |
| Parse | Code | Strict JSON parse with fallback; rebuilds binary from base64 |
| Assemble | Code | De-duplication, group split, 15 MB batching, file prefixes |
| Deliver | Gmail send | Two messages; business one carries the accountant in CC |

The Gmail query is deliberately narrow: `has:attachment filename:pdf`, the month window, an invoice/receipt keyword group, and exclusions for the accountant's mailbox. It never scans the whole mailbox.

## Engineering decisions that mattered

### 1. Gmail attachments need `simple: false`

The Gmail node's simplified output omits bodies and attachments. Attachment downloads also require `options.downloadAttachments` and a binary property prefix. Use simplified mode only when the workflow never touches the file.

### 2. Binary data is a pointer in Code nodes

On this release, `item.binary.<property>.data` inside a Code node returns the storage mode (`database`), not base64. Read the bytes with `await helpers.getBinaryDataBuffer(itemIndex, 'data')`. Passing one document's base64 into a JSON request body is the only reliable way to hand it to an HTTP-based OCR service.

### 3. HTTP Request nodes run items in parallel

The node builds all item requests and awaits `Promise.allSettled`. Twenty-five document uploads reach the OCR service at once and it starts failing. Set `options.batching.batch.batchSize = 1` with a `batchInterval` (2.5 s worked) to pace calls; requests still start on a schedule rather than waiting for completion, so keep the interval near the service's normal latency.

### 4. A stateless MCP tool call is enough through the gateway

The LiteLLM MCP gateway accepts `tools/call` with the API key and no session handshake for this server. The response is `text/event-stream`; parse the last `data:` frame, then read `result.structuredContent.result`, falling back to `result.content[].text`. Treat `result.isError`, `Error calling tool` and `RuntimeError` as failures. Without that guard an error string is longer than 40 characters and will be misread as "not a company document".

Password-protected PDFs surface as errors containing `password`/`encrypt`. They are excluded from both reports and named in a "skipped" note; they are never silently routed.

### 5. Classification is deterministic and auditable

Match the company's printed identity in the OCR text:

- company name in Latin (with flexible whitespace),
- company name in Cyrillic,
- VAT/registration number.

Any match means the document involves the company. No match plus readable text means it does not. No match plus unreadable text means **Unknown**, and Unknown is routed to the business report for human review, never to personal. This intentionally includes non-invoice documents that carry the company identity (customs declarations, powers of attorney), because those are relevant to the same purchase.

### 6. Field extraction: use a non-reasoning model and bound the prompt

The first extractor used a reasoning model through the gateway. On invoices with dozens of line items it consumed the whole completion budget on hidden reasoning and returned an empty `message.content` with `finish_reason: length`. Raising the budget to 2,500 tokens did not help.

What worked:

- a non-reasoning chat model (`go/kimi-k3` at the time of writing);
- `response_format: {"type": "json_object"}`, `temperature: 0`;
- OCR text capped to the first ~3,000 characters (invoice number, date, parties and totals are at the top; line-item tables are noise);
- a fixed key list, explicit "null when absent", "never guess", ISO dates and dot-decimal amounts.

A reasoning model (`go/deepseek-v4.1-flash`) was consistently unusable for this task at this size. This is a model-behavior observation, not a general claim about the model.

The gateway can also return HTTP 429 when the team's provider allowance is exhausted. The extraction step is set to continue on error, so a throttled run still delivers the PDFs with empty field cells. That trade-off is deliberate: a usable report with missing numbers beats no report.

### 7. Assembly rules

- **De-duplicate by content**, not by filename: lowercase name + byte length + head/tail of the encoded payload. The same invoice is commonly attached to both a client email and a forwarded copy to the accountant.
- **Batch below the provider limit**: Gmail rejects messages over 25 MB including base64 overhead; batches are capped at 15 MB decoded.
- **Name files by meaning**, not by mailbox: prefixes distinguish company / other / unknown, and a running number keeps names unique across batches.
- **One send node, per-item routing**: the builder emits one item per (group, batch) with `to`, `cc`, `subject`, `html` and `attachmentProps`; the Gmail node reads each field per item.

## Failure behavior

| Condition | Observed behavior |
|---|---|
| No PDFs match the query | Chain stops; no email is sent |
| A mailbox returns nothing | Merge still emits the other mailbox |
| OCR fails / throttles | Document becomes Unknown and goes to the business report |
| Password-protected PDF | Excluded and listed in a "skipped" note |
| LLM throttled (429) | Email still sends; field cells show `—` |
| LLM returns invalid JSON | Row keeps classification and file, fields show `—` |
| More than 15 MB of attachments | Multiple emails, labelled part n/m |
| Duplicate attachments | Removed before grouping |

## Verification (sanitized)

On a November dataset of 25 PDF attachments across two mailboxes:

- 25/25 OCR calls succeeded after pacing was added; one document was password-protected and excluded.
- 14 documents matched the company identity, 10 did not, 1 was unreadable.
- Duplicate removal left 12 company attachments and 6 personal ones.
- Field extraction returned valid JSON for 25/25 documents once the non-reasoning model and bounded prompt were in place.
- Two emails were accepted by the provider (local execution 14).

Earlier local runs (9–12) are retained privately as evidence of the failure modes above: parallel OCR overload, error strings misread as "no match", empty reasoning-model output, and one ambiguous d/m date.

## Not covered

- Scanned or photographed invoices: OCR quality drives every downstream field. Only text-based and cleanly parsed PDFs were exercised.
- Non-Gmail providers, shared mailboxes and delegated access.
- Multiple currencies per document, credit notes and partial payments.
- Statement reconciliation or any accounting-system import.

## Reuse notes

The pipeline is provider-agnostic if the OCR and extraction steps are swapped: the contract is "PDF bytes in, text out" and "text in, fixed JSON out". Keep the query window and the accountant exclusion configurable; keep all mailbox addresses and credentials in the target instance, never in this repository.
