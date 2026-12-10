# Obscura documentation

Welcome to the Obscura wiki. The [source for these guides](https://github.com/h4ckf0r0day/obscura/tree/main/docs)
is maintained in the repository. If you're using an installed binary, check
[the latest release](https://github.com/h4ckf0r0day/obscura/releases/latest) or open the docs at your release's tag.

Obscura is an independent headless browser engine written in Rust. It runs
JavaScript through V8 and provides a Chrome DevTools Protocol endpoint for
Puppeteer and Playwright. These docs describe the code on `main`; installed
release versions may differ.

Rendering and stealth are both first-class capabilities. Release builds
support screenshots, scroll-aware layout, activity-driven CDP screencasting,
and raster PDF export; stealth builds retain all of those surfaces while adding
the wreq/BoringSSL transport and browser-identity protections.

## Quickstart

- [Installation](Installation)
- [Your first fetch](Your-first-fetch)
- [Extract data](Extract-data)
- [Connect Puppeteer or Playwright](Connect-Puppeteer-or-Playwright)

## Guides

- [Build from source](Build-from-source)
- [WebGL 1 preview (Linux x86-64)](WebGL-preview)
- [Configure stealth and proxies](Configure-stealth-and-proxies)
- [Manage identities](Manage-identities)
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
