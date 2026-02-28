# Migration Guide

## v1.0.0 → v1.0.1

### Bug fixes (no API changes)

- Fixed `package.json` exports: ESM entry was pointing to `index.mjs` instead of `index.js`
- Added `Accept: application/json` header to all JSON requests (backend uses content negotiation)
- Removed `staging` and `baseUrl` constructor options from the public API

**Action required:** Upgrade to `1.0.1`. No code changes needed.

```bash
npm install formatex-sdk@latest
```

---

## Future Breaking Changes Policy

- **Patch** (`1.0.x`) — bug fixes, no API changes
- **Minor** (`1.x.0`) — new methods added, backwards compatible
- **Major** (`x.0.0`) — breaking changes; migration guide will be published here

All breaking changes will be announced in [CHANGELOG.md](https://github.com/forma-tex/npm-sdk/blob/main/CHANGELOG.md) and this wiki.
