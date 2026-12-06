# Document Signer

Sign PDFs and document photos right in your browser — and work on PDFs with six built-in tools. Free, open source, no account, no uploads.

**Live app:** https://shanstud.github.io/document-signer/

Drop in a PDF or a photo of a document, place your signature on it, and download the signed PDF. Everything runs on your own device: your document is never uploaded to a server, because there is no server.

## What it does

- **Sign any PDF or document photo** (PNG/JPG), including multi-page PDFs
- **Three ways to sign** — draw it, type it in a handwriting style, or upload a photo of your signature (white background removed automatically)
- **More than one signer** — a signature library lets several people sign the same document; hand the device to the next person and the pad starts clean every time
- **Add text, dates and ticks** anywhere on any page — drag and resize everything into place
- **Works on phone and desktop**, light and dark mode
- **Built-in sample agreement** so you can try it instantly

## PDF tools included

The same privacy-first model — everything happens on your device:

- **Merge PDF** — combine several PDFs into one, in the order you choose
- **Split PDF** — extract page ranges (like 1-3, 5) or save every page as its own PDF
- **Organize PDF** — see every page as a thumbnail; reorder, rotate or delete pages, then save
- **Images to PDF** — turn PNG/JPG images into a PDF, with fit, A4 or Letter page sizing
- **PDF to Images** — save each page of a PDF as a PNG or JPG image
- **Compress PDF** — rebuilds a PDF at a quality you choose; it shows the real before-and-after sizes and never promises a percentage saving

## Privacy

This app was built privacy-first:

- Your documents are processed **entirely on your device** and are **never uploaded** — there is no document server and no database.
- No accounts, no sign-ups, no document storage.
- **Usage-event counting only:** the page sends a visit / download-click ping to a public counter (Abacus) so we can tell if anyone is using it. Those requests contain only an event name — no document, signature, name or file. The counter and other providers may receive standard network information such as IP address and browser details. Totals are public and count events, not verified unique people: [visits](https://abacus.jasoncameron.dev/get/document-signer-shanstud-v1/visits) · [downloads](https://abacus.jasoncameron.dev/get/document-signer-shanstud-v1/downloads) · [signed downloads](https://abacus.jasoncameron.dev/get/document-signer-shanstud-v1/signed-downloads)
- The PDF engine runs from code embedded in the page itself; the two code libraries load from public CDNs **with integrity checks**, so your browser verifies them before running them.
- Don't take our word for it — the code is right here in this repository. Read it, or disconnect from the internet after the page loads and it still works.

## Use it

- **Online:** open the live app link above — nothing to install.
- **Your own copy:** download `index.html` and open it in any modern browser, or host it on any static host (GitHub Pages, Netlify, your own server). It is a single file with no build step.

## Feedback — tell us what you want

Feature requests and bug reports are welcome in [Issues](../../issues). Tell us which tools you want next — the roadmap is driven by what people actually ask for.

## Roadmap

- More tools in the same style, driven by your requests — OCR and batch workflows are candidates
- More signature and form-filling options, based on your feedback

## Security

PDF.js runs with `isEvalSupported: false` in this app, which is Mozilla's documented workaround for CVE-2024-4367 (arbitrary JavaScript execution via malicious PDF fonts in PDF.js before 4.2.67). A full PDF.js upgrade is on the roadmap; the workaround closes the known attack path in the meantime. Please report security issues via GitHub Issues.

## Licence

MIT — see [LICENSE](LICENSE). Use it, share it, build on it.

## Use it with your AI assistant — the Document Signer skill

There is a free, installable **skill** version of Document Signer, so your AI assistant can sign PDFs for you and point you to the live app:

**Skill repo:** https://github.com/shanstud/document-signer-skill

One-line install (tested): `npx skills add shanstud/document-signer-skill` — full instructions are in that repo's README. The skill never uploads your documents either — signing happens locally, or in your own browser via the live app above.

The same tools are also available as an MCP connector for AI assistants (Claude Desktop, Claude Code, Cursor, ChatGPT and other MCP clients): https://github.com/shanstud/document-signer-mcp

## Usage so far

Usage-event totals (visits / downloads) are public at the Abacus links in the Privacy section above — no account needed to check whether people are using it.
