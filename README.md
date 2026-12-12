# ondc-buyer-flows (archived)

Request/response payloads from a buyer app (BAP) completing the ONDC retail (`ONDC:RET10`, grocery)
pre-production flows, plus the IGM (issue and grievance management) flows. Protocol `core_version`
1.2.0 for transactions and 1.0.0 for IGM. Useful as fixtures when building or testing an ONDC
buyer or seller app.

> **Anonymized.** Network participant IDs and URIs, people, phone numbers, emails, addresses, GPS,
> tax, licence and bank details are all replaced with placeholders (`*.example.com`, `9999999999`,
> `Test User`, ...). Signatures are stripped, so these payloads will not verify. Catalog items are
> left as they were. Not maintained.

| Flow | Scenario | Key calls |
|---|---|---|
| [FLOW 1](FLOW%201/) | Catalog: full refresh and incremental search | `search`, `on_search` |
| [FLOW 2](FLOW%202/) | Order placed and delivered | `select` → `init` → `confirm` → `on_status` (packed, out for delivery, delivered) |
| [FLOW 3](FLOW%203/) | Item out of stock at select, then order delivered | `on_select` (out of stock) → ... → delivered |
| [FLOW 4](FLOW%204/) | Buyer-side cancellation | `cancel`, `on_cancel` |
| [FLOW 5](FLOW%205/) | Seller-side cancellation after pickup, return to origin | `on_cancel`, `on_status` (RTO delivered) |
| [FLOW 6](FLOW%206/) | Delivered, then part-cancel and reverse-QC return with settlement | `update`, `on_update` |
| [FLOW 7](FLOW%207/) | Full catalog rejected by the buyer app | `catalog_rejection` |
| [FLOW 8](FLOW%208/) | Full catalog search | `search`, `on_search` |
| [FLOW 9](FLOW%209/) | Incremental catalog rejected | `catalog_rejection` |
| [IGM/FLOW 1](IGM/FLOW%201/), [IGM/FLOW 2](IGM/FLOW%202/) | Issue raised, processed, resolved and closed | `issue`, `on_issue`, `issue_status`, `issue_close` |

`utility_response.json` in each flow is the pre-production log validator's report for that run.

## License

MIT. The ONDC protocol specifications themselves are published by ONDC.
