# FormaTex Node.js SDK — Wiki

Welcome to the official wiki for the **FormaTex Node.js / TypeScript SDK** (`formatex-sdk`).

## Quick Links

| | |
|--|--|
| 📦 npm | [npmjs.com/package/formatex-sdk](https://www.npmjs.com/package/formatex-sdk) |
| 📖 API Docs | [formatex.io/docs](https://formatex.io/docs) |
| 🔑 Dashboard | [app.formatex.io](https://app.formatex.io) |
| 🐛 Issues | [GitHub Issues](https://github.com/forma-tex/npm-sdk/issues) |
| 📋 Changelog | [CHANGELOG.md](https://github.com/forma-tex/npm-sdk/blob/main/CHANGELOG.md) |

## Wiki Pages

- [[Authentication]] — API keys, security, rotation
- [[Error Handling]] — All error classes and how to handle them
- [[Rate Limits]] — Limits per plan, retry strategy
- [[Sync vs Async Compilation]] — When to use each approach
- [[Multi-File Compilation]] — Attach images, `.bib`, `.cls` files
- [[Engines]] — pdflatex vs xelatex vs lualatex vs latexmk
- [[Migration Guide]] — Breaking changes between versions

## Installation

```bash
npm install formatex-sdk
```

Requires **Node.js ≥ 18**.

## Minimal Example

```ts
import { FormaTexClient } from "formatex-sdk";
import { writeFileSync } from "fs";

const client = new FormaTexClient("your-api-key");

const result = await client.compile(`
  \\documentclass{article}
  \\begin{document}Hello, \\LaTeX!\\end{document}
`);

writeFileSync("output.pdf", result.pdf);
```

Get your API key from the [dashboard](https://app.formatex.io).
