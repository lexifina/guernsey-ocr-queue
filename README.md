# guernsey-ocr-queue

Official scanned documents waiting for OCR: laws, regulations, gazettes and court decisions of Guernsey, as the publishers put them online or as web archives (the Wayback Machine, Arquivo.pt, Common Crawl) kept them. These PDFs have no usable text layer, so they cannot yet join the law corpus `guernsey-law` of [lexifina/global-law](https://github.com/lexifina/global-law). **Contributions of OCR are welcome** (see below).

21 PDFs (21 manifest entries: a document found at more than one URL shares its PDF), 24 MB, from 4 source hosts, 2003 to 2024 where a year is known. Most from: alderney.gov.gg (16), guernseyregistry.com (2), www.guernseyregistry.com (2), water.gg (1).

- `files/<sha256>.pdf`: each document once, unchanged, as the publisher or the archive served it.
- `manifest.jsonl`: one line per source URL: the URL, the copy it was taken from (`copy_from`, `copy_url`), the host, the type, number, date and title where the fleet's catalogue gives them (`title_from` says where a title came from; nothing is guessed), the number of pages, why it is queued (`why_scan`) and the global-law corpus it belongs to once read.

## Contributing OCR

1. Pick documents from `manifest.jsonl` (by `sha256`).
2. OCR the PDF in `files/<sha256>.pdf` (English), and check the text against the scan: the wording must match the official document exactly.
3. Open a pull request adding `text/<sha256>.md` with the text, and say in the description which tool you used and how you checked it.

Lexifina then commits each checked text into its law corpus, dated by the act's own date, with the source URL from the manifest. Nothing here is checked law text until then.

## Licence

The documents are official acts and records as published by the state or its institutions (or by the regional and international bodies whose acts apply there), published here unchanged with their source URL in `manifest.jsonl`. Lexifina's arrangement (manifest, layout) is CC0 1.0. See LICENSE.
