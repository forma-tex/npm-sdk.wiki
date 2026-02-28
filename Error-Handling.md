# Error Handling

The SDK uses a typed error hierarchy. All errors extend `FormaTexError`.

## Error Classes

```ts
import {
  FormaTexError,        // Base class — unexpected/server errors
  AuthenticationError,  // 401 — invalid or revoked API key
  CompilationError,     // 422 — LaTeX source has errors
  RateLimitError,       // 429 — too many requests
  PlanLimitError,       // 403 — quota exhausted or plan restriction
} from "formatex-sdk";
```

## Full Error Handler Pattern

```ts
try {
  const result = await client.compile(latex);
  writeFileSync("out.pdf", result.pdf);

} catch (err) {
  if (err instanceof CompilationError) {
    // LaTeX syntax/semantic error
    console.error("Compilation failed:", err.message);
    console.error("--- Compiler log ---");
    console.error(err.log);   // full pdflatex/xelatex output

  } else if (err instanceof AuthenticationError) {
    // Key is invalid, revoked, or missing
    console.error("Bad API key — check your FORMATEX_API_KEY env var");

  } else if (err instanceof PlanLimitError) {
    // Monthly quota exceeded or feature not on current plan
    console.error("Plan limit hit — upgrade at https://app.formatex.io/billing");

  } else if (err instanceof RateLimitError) {
    // Sent too many requests too quickly
    console.error(`Rate limited — retry in ${err.retryAfter}s`);
    await sleep(err.retryAfter * 1000);
    // then retry...

  } else if (err instanceof FormaTexError) {
    // Any other API error (5xx, unexpected responses)
    console.error(`API error ${err.status}:`, err.message);

  } else {
    // Network error, timeout, Node.js fetch failure
    throw err;
  }
}
```

## Error Properties

| Class | Extra Properties |
|-------|-----------------|
| `FormaTexError` | `.status` (HTTP code), `.message`, `.data` (raw body) |
| `CompilationError` | `.log` (full compiler output) |
| `RateLimitError` | `.retryAfter` (seconds until retry allowed) |

## Reading the Compiler Log

When you catch a `CompilationError`, always log `err.log` — it contains the full TeX engine output and will show you the exact line and error:

```
! Undefined control sequence.
l.5 \someUndefinedCommand
```

## Network Errors

Network failures (DNS, timeout, connection refused) are **not** `FormaTexError` — they bubble up as native `TypeError` (fetch failed) or `DOMException` (abort). The SDK will throw a `DOMException` with `name: "AbortError"` if the request exceeds `timeout` ms.

```ts
try {
  await client.compile(latex, { timeout: 10 });
} catch (err) {
  if (err?.name === "AbortError") {
    console.error("Request timed out");
  }
}
```
