# Psyche Research working instructions

Read docs/STATUS.md, docs/DECISIONS.md, the delivery epic and relevant issues, current git state and outstanding checks before each cycle. Keep the current tree and remote evidence authoritative; do not duplicate completed work or take over another owner's edits. The user selected Vercel; managed PostgreSQL is the hosted target and SQLite is local only.

Implement reviewable slices and test product guarantees. Serialize migrations and overlapping service edits. Independently review authorization, moderation, publication, versioning, storage and sensitive-data changes. Agent code review is not scientific peer review or a security certification. Record exact commands, first failures, results, skipped/unrun coverage and revision. Local/CI, rendered-browser, hosted, human acceptance and launch are separate states.

Keep eligibility open and intake bounded. Moderation is not scientific validation; peer reviews/vouches remain unavailable until their own milestone passes. Reputation is disabled and cannot affect product decisions. Familiars have no publication authority or private production credentials. Never execute submitted code, fetch private materials, seed fabricated research or expose drafts in issues, logs, previews, static bundles or exports.

Planning issue/label maintenance is authorized. Production deployment, public launch, payments, new persistent credentials, external communications, destructive changes, accepting agreements and PR approvals require their applicable separate authorization. Do all safe preparation first so any requested approval concerns a concrete reviewable result. Keep intake paused until actual operating acceptance.

Write every prose paragraph as one logical source line in chat and rendered Markdown; blank lines separate paragraphs. Preserve semantic lists/tables/headings/fences, but remove artificial wrapping before publishing. Inspect the exact final serialized issue/PR/comment payload and use rendered preview when available. Do not publish mid-paragraph line breaks, trailing-double-space breaks or HTML breaks for ordinary prose.

<!-- VERCEL BEST PRACTICES START -->
## Best practices for developing on Vercel

These defaults are optimized for AI coding agents (and humans) working on apps that deploy to Vercel.

- Treat Vercel Functions as stateless + ephemeral (no durable RAM/FS, no background daemons), use Blob or marketplace integrations for preserving state
- Edge Functions (standalone) are deprecated; prefer Vercel Functions
- Don't start new projects on Vercel KV/Postgres (both discontinued); use Marketplace Redis/Postgres instead
- Store secrets in Vercel Env Variables; not in git or `NEXT_PUBLIC_*`
- Provision Marketplace native integrations with `vercel integration add` (CI/agent-friendly)
- Sync env + project settings with `vercel env pull` / `vercel pull` when you need local/offline parity
- Use `waitUntil` for post-response work; avoid the deprecated Function `context` parameter
- Set Function regions near your primary data source; avoid cross-region DB/service roundtrips
- Tune Fluid Compute knobs (e.g., `maxDuration`, memory/CPU) for long I/O-heavy calls (LLMs, APIs)
- Use Runtime Cache for fast **regional** caching + tag invalidation (don't treat it as global KV)
- Use Cron Jobs for schedules; cron runs in UTC and triggers your production URL via HTTP GET
- Use Vercel Blob for uploads/media; Use Edge Config for small, globally-read config
- If a deployment URL returns a Vercel Deployment Protection 401/403, retry the same URL with `vercel curl <url>`; don't disable protection or manage bypass secrets manually
- Add OpenTelemetry via `@vercel/otel` on Node; don't expect OTEL support on the Edge runtime
- Enable Web Analytics + Speed Insights early
- Use AI Gateway for model routing, set AI_GATEWAY_API_KEY, using a model string (e.g. 'anthropic/claude-sonnet-4.6'), Gateway is already default in AI SDK
  needed. Always curl https://ai-gateway.vercel.sh/v1/models first; never trust model IDs from memory
- For durable agent loops or untrusted code: use Workflow (pause/resume/state) + Sandbox; use Vercel MCP for secure infra access
<!-- VERCEL BEST PRACTICES END -->
