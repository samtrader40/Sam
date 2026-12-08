# Data Model and Persistence Design

## Principles
Use a relational source of truth, stable identifiers, foreign-key integrity, explicit lifecycle states, provenance, and auditable history. Keep original extracted values alongside normalized values.

## Core entities
- sources: registry metadata, authority tier, access method, status, review dates.
- source_runs: run ID, source, start/end, status, counts, errors, adapter version.
- source_observations: extracted candidate payload, URL, timestamps, fingerprint, parser version.
- items: canonical item identity, type, preferred title, summary, status, first/last seen.
- item_sources: many-to-many links between items and observations, including evidence role.
- categories and item_categories: controlled taxonomy and multi-label assignment.
- entities: organizations, locations, and recurring event series; people only where necessary.
- verification_records: state transitions, checks, evidence, reviewer, and reason.
- duplicate_decisions: candidate pairs, signals, outcome, reviewer, reversibility metadata.
- analysis_results: model/provider/version, prompt/schema version, scores, generated text, evidence.
- review_queue: reason, priority, assignee, status, resolution.
- reports and report_items: report metadata and ordered canonical item membership.
- delivery_logs: channel, destination reference, idempotency key, status, attempts, timestamps.
- audit_logs and system_logs: actor, action, correlation ID, severity, safe structured context.

## Canonical item fields
Item ID, item type, original title, Arabic title, Arabic summary, canonical URL where applicable, publisher, publication/update/deadline/event timestamps as separate fields, timezone, location, eligibility, status, verification state, created/first-seen/last-seen timestamps. If multiple dates or sources conflict, use a date-facts child table or equivalent provenance model.

## Integrity
Unique constraints for stable identifiers and delivery idempotency keys. Index URLs, dates, type, status, source, and taxonomy. Use transactions for merges, reviews, and report publication. Archive rather than destructively delete published records.

## Retention and privacy
Define retention for raw captures and logs before production. Keep canonical records and audit trails under documented policy. Avoid unnecessary personal data. Restrict reviewer/admin data and credentials.

This is a logical model, not final SQL. Validate physical schema, indexes, constraints, and migrations against query patterns and scale before coding.
