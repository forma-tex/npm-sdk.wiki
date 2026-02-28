# Rate Limits

## Default Limits

Limits are enforced per API key and depend on your plan:

| Plan | Compilations/month | Requests/min |
|------|--------------------|--------------|
| Free | 50 | 10 |
| Developer | 500 | 30 |
| Pro | 2,000 | 60 |
| Scale | 10,000 | 120 |

Check current limits in your [dashboard](https://app.formatex.io/usage) or via the SDK:

```ts
const usage = await client.getUsage();
console.log(`${usage.compilationsUsed}/${usage.compilationsLimit} this month`);
```

## When You're Rate Limited

The API returns `429 Too Many Requests` with a `Retry-After` header. The SDK surfaces this as `RateLimitError`:

```ts
import { RateLimitError } from "formatex-sdk";

catch (err) {
  if (err instanceof RateLimitError) {
    console.log(`Retry after ${err.retryAfter} seconds`);
  }
}
```

## Exponential Backoff

For batch processing, implement exponential backoff with jitter:

```ts
async function compileWithRetry(client, latex, maxAttempts = 4) {
  for (let attempt = 1; attempt <= maxAttempts; attempt++) {
    try {
      return await client.compile(latex);
    } catch (err) {
      if (!(err instanceof RateLimitError) || attempt === maxAttempts) throw err;

      const base = err.retryAfter * 1000;
      const jitter = Math.random() * 1000;
      const delay = base * Math.pow(2, attempt - 1) + jitter;

      console.log(`Rate limited — waiting ${Math.round(delay)}ms (attempt ${attempt})`);
      await new Promise(r => setTimeout(r, delay));
    }
  }
}
```

## Monthly Quota

When your monthly compilation quota is exhausted, the API returns `403` which maps to `PlanLimitError`. This is **not** a temporary condition — you need to:

1. Upgrade your plan at [app.formatex.io/billing](https://app.formatex.io/billing), or
2. Enable Pay-As-You-Go in your dashboard settings

Monthly quotas reset on the 1st of each month (UTC).

## Batch Processing Tips

- Use **async compilation** (`client.asyncCompile`) for large batches — it avoids holding HTTP connections open
- Process in parallel but cap concurrency (e.g. `p-limit` or a semaphore)
- Check `usage.compilationsLimit - usage.compilationsUsed` before starting a large batch
