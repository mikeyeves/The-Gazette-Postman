# The Gazette (UK) - Postman

Postman collection for the free data API of [The Gazette](https://www.thegazette.co.uk), the UK's official public record (London Gazette since 1665, plus the Edinburgh and Belfast Gazettes).

Useful for family history: **naturalisation lists** (name, former nationality, occupation, address, date), **deed-poll change-of-name notices**, deceased estates, bankruptcies, partnerships, and military commissions and honours.

No key needed. Add `/data.json` or `/data.feed` to the website's search URL.

## Import
In Postman: **Import > Link** and paste
`https://raw.githubusercontent.com/mikeyeves/The-Gazette-Postman/main/The_Gazette_Notices.postman_collection.json`

## Requests
| Folder | Requests |
|---|---|
| 1 Search notices | Full-text search (JSON), with date range, Atom feed |
| 2 Issue pages | Page PDF, page HTML |
| 3 Website | Search page |

The page text comes from OCR, so search spelling variants too.

Tested 2 Dec 2026. Not affiliated with The Gazette (TSO / The National Archives). Gazette content is Crown copyright, reusable under the Open Government Licence.
