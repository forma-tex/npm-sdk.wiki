# Authentication

## Getting an API Key

1. Sign up at [app.formatex.io](https://app.formatex.io)
2. Go to **Dashboard → API Keys → Create Key**
3. Copy the key — **it is shown only once**

## Using the Key

Pass the raw key to the client constructor:

```ts
import { FormaTexClient } from "formatex-sdk";

const client = new FormaTexClient("fx_your_api_key_here");
```

The SDK sends it as the `X-API-Key` header on every request. You never need to set headers manually.

## Keeping Keys Secure

- **Never hardcode keys in source code** — use environment variables:

```ts
const client = new FormaTexClient(process.env.FORMATEX_API_KEY!);
```

```bash
# .env (never commit this file)
FORMATEX_API_KEY=fx_your_api_key_here
```

- Add `.env` to your `.gitignore`
- In CI/CD, use secrets (GitHub Actions Secrets, Vercel env vars, etc.)
- Grant keys the minimum scope needed — prefer short expiry on untrusted environments

## Key Rotation

1. Create a new key in the dashboard
2. Deploy with the new key
3. Revoke the old key once traffic has fully migrated

Revoking a key is instant and irreversible. Deleted keys cannot be recovered.

## Multiple Keys

You can have multiple keys (limit depends on your plan). Use separate keys per environment:

| Environment | Key |
|-------------|-----|
| Production | `fx_prod_...` |
| Staging | `fx_stg_...` |
| CI | `fx_ci_...` |

## API Key vs JWT

The SDK uses **API keys** only. JWT tokens are for the FormaTex dashboard web app and are not supported by this SDK.
