Obscura is an open-source headless browser engine written in Rust. It runs JavaScript via V8, speaks the Chrome DevTools Protocol, and works as a drop-in replacement for headless Chrome with Puppeteer and Playwright.

## Versus headless Chrome

| Metric      | Obscura  | Headless Chrome |
| ----------- | -------- | --------------- |
| Memory      | 30 MB    | 200+ MB         |
| Binary size | 70 MB    | 300+ MB         |
| Startup     | Instant  | ~2s             |
| Page load   | 85 ms    | ~500 ms         |
| Anti-detect | Built-in | None            |
| Puppeteer   | Yes      | Yes             |
| Playwright  | Yes      | Yes             |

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
- [Use as a Rust library](Use-as-a-Rust-library)
- [Persist cookies and storage](Persist-cookies-and-storage)
- [Intercept and modify requests](Intercept-and-modify-requests)
- [Run in production at scale](Run-in-production-at-scale)

## Reference

- [CLI reference](CLI-reference)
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
