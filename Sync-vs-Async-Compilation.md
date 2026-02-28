# Sync vs Async Compilation

The SDK offers two compilation modes. Choose based on document size and your use case.

## Sync — `client.compile()`

The HTTP request stays open until the PDF is ready. Simple but has a ceiling.

```ts
const result = await client.compile(latex);
// result.pdf → Buffer ready immediately
writeFileSync("out.pdf", result.pdf);
```

**Use sync when:**
- Document compiles in < 30 seconds
- You want the simplest code
- You're building a web endpoint that returns the PDF in the same request

**Limit:** Plan-dependent timeout (typically 30–120 seconds). Long documents or many `\input` passes will hit this.

## Async — `client.asyncCompile()` + `client.waitForJob()`

Submit the job and get a job ID immediately. Poll for completion separately.

```ts
// 1. Submit — returns instantly
const job = await client.asyncCompile(latex, { engine: "lualatex" });
console.log(job.jobId, job.status); // "abc-123", "pending"

// 2. Wait — polls every 2s until done (or throws on failure)
const result = await client.waitForJob(job.jobId, {
  pollInterval: 2_000,   // check every 2 seconds
  timeout: 300_000,      // give up after 5 minutes
});

writeFileSync("out.pdf", result.pdf);
```

**Use async when:**
- Document is large (books, theses, reports)
- You're processing a batch of documents
- You want to show a progress indicator to the user
- You need to decouple submission from retrieval

## Manual Polling

When you need more control than `waitForJob`:

```ts
const job = await client.asyncCompile(latex);

while (true) {
  const status = await client.getJob(job.jobId);

  if (status.status === "completed") {
    const pdf = await client.getJobPdf(job.jobId); // one-time download
    writeFileSync("out.pdf", pdf);
    break;
  }

  if (status.status === "failed") {
    console.error("Failed:", status.error);
    console.error("Log:", status.log);
    break;
  }

  // status is "pending" or "processing"
  await new Promise(r => setTimeout(r, 2000));
}
```

## Job Lifecycle

```
submitted → pending → processing → completed
                                 → failed
```

- `pending` — queued, not yet started
- `processing` — engine is running
- `completed` — PDF ready, call `getJobPdf()` to download
- `failed` — LaTeX error or timeout; check `status.log`

## Cleanup

PDFs are auto-deleted after the first download. You can also delete explicitly:

```ts
await client.deleteJob(jobId);
```

## Comparison

| | `compile()` | `asyncCompile()` |
|-|-------------|-----------------|
| Returns | PDF immediately | Job ID immediately |
| HTTP connection | Open until done | Returns at once |
| Best for | < 30s docs | Large / batch |
| Poll required | No | Yes |
| Timeout | Plan limit | 5 min default |
