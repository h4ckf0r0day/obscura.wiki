# Obscura documentation

The [repository documentation](https://github.com/h4ckf0r0day/obscura/tree/main/docs)
is the official documentation. This wiki mirrors those guides.

Obscura is an independent headless browser engine written in Rust. It runs
JavaScript through V8 and provides a Chrome DevTools Protocol endpoint for
Puppeteer and Playwright. These docs describe the code on `main`; installed
release versions may differ.

## Versus headless Chrome

| Metric      | Obscura  | Headless Chrome |
| ----------- | -------- | --------------- |
| Memory      | 30 MB    | 200+ MB         |
| Binary size | ~70 MiB  | 300+ MB         |
| Startup     | Instant  | ~2s             |
| Page load   | 85 ms    | ~500 ms         |
| Anti-detect | Built-in | None            |
| Puppeteer   | Yes      | Yes             |
| Playwright  | Yes      | Yes             |

Release builds support screenshots, CDP screencasting, and raster PDF export.
Stealth builds also use the wreq/BoringSSL transport and tracker blocklist.

## Quickstart

- [Installation](Installation)
- [Your first fetch](Your-first-fetch)
- [Extract data](Extract-data)
- [Connect Puppeteer or Playwright](Connect-Puppeteer-or-Playwright)

## Guides

- [Build from source](Build-from-source)
- [Configure stealth and proxies](Configure-stealth-and-proxies)
- [Markdown extraction](Markdown-extraction)
- [Use with Puppeteer](Use-with-Puppeteer)
- [Use with Playwright](Use-with-Playwright)
- [Use the MCP server](Use-the-MCP-server)
- [Watch agent sessions live](Watch-agent-sessions-live)
- [Use as a Rust library](Use-as-a-Rust-library)
- [Persist cookies and storage](Persist-cookies-and-storage)
- [Intercept and modify requests](Intercept-and-modify-requests)
- [Run in production at scale](Run-in-production-at-scale)

## Reference

- [CLI reference](CLI-reference)
- [CDP media reference](CDP-media)
- [Environment variables](Environment-variables)

## Contributing

- [Architecture overview](Architecture-overview)
- [Adding a CDP method or Web API](Adding-a-CDP-method-or-Web-API)
- [Testing and debugging](Testing-and-debugging)

## Links

- Source: https://github.com/h4ckf0r0day/obscura
- Releases: https://github.com/h4ckf0r0day/obscura/releases
- Issues: https://github.com/h4ckf0r0day/obscura/issues

License: Apache-2.0.
