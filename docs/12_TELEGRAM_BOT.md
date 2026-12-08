# Telegram Bot Specification

## Role
Telegram is SAM's primary delivery and lightweight interaction channel. The bot presents information already processed and authorized by SAM; it is not the collection engine or canonical database.

## Delivery policy
Automated processing with human review for uncertain, conflicting, high-impact, or flagged records. Approved daily briefs may be delivered automatically. Priority alerts use a stricter publication gate; human approval is required unless an explicitly approved low-risk rule applies.

## Access
Use an allowlist or explicit enrollment for private commands and administrative actions. Public-channel posting requires a separately configured destination and administrator authorization. Never expose admin commands to ordinary readers.

## Proposed commands
- /start — explain SAM and access rules.
- /help — command guide.
- /latest — latest published brief.
- /opportunities — recent active opportunities.
- /research — recent research/publications.
- /events — upcoming conferences/events.
- /search terms — search published records.
- /item ID — show a record and its sources.
- /sources — source coverage summary where authorized.
- /status — limited service status for administrators.

Finalize commands and result limits during implementation. Validate input and paginate.

## Message design
Arabic-first, mobile-readable, concise. Each item shows type, title, key dates, eligibility/location when verified, verification note when relevant, and original source link. Preserve original titles. Split long messages safely within Telegram limits.

## Reliability
Use delivery idempotency keys based on report/version/destination. Persist attempts and Telegram message IDs. Handle rate limits and retry-after responses. Retry transient failures with backoff; do not retry permanent errors indefinitely. Prevent duplicate publication after restarts.

## Security and operations
Store bot token in environment/secret manager, never Git. Restrict webhook/polling configuration, validate webhook secrets where applicable, protect admin IDs, minimize stored chat data, and rotate exposed credentials. Provide dry-run, test destination, preview, pause switch, logs, and manual resend with duplicate safeguards. Bot failure must not corrupt canonical records or halt collection.
