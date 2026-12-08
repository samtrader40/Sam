# System Architecture

## Style
SAM uses a modular, pipeline-oriented architecture with explicit boundaries between source adapters, processing services, persistence, reporting, and delivery. A modular monolith is preferred initially over microservices to reduce operational complexity; boundaries should permit later extraction if justified.

## Logical pipeline
Source Registry → Scheduler/Run Manager → Source Adapters → Raw Capture → Extraction → Normalization → Validation → Deduplication → Classification and Analysis → Review Queue → Canonical Database → Report Builder → Telegram / API / Dashboard / Archive.

Raw captures and canonical records are distinct. Reprocessing should be possible without recollecting source pages where lawful and practical.

## Components
- Source Registry: source metadata and collection policy.
- Scheduler: triggers jobs and controls concurrency.
- Adapters: RSS/Atom, documented APIs, HTML, and permitted browser-rendered pages only where necessary.
- Processing: parsing, normalization, validation, matching, classification, scoring, and summarization.
- Review: human decisions and overrides.
- Storage: relational database for canonical entities and audit metadata.
- Delivery: report generation and Telegram integration.
- Interfaces: API and dashboard over a permission-checked service layer.
- Observability: logs, metrics, health checks, and alerts.

## Technology direction
Python is preferred. Consider typed validation models, maintained HTTP/feed and HTML parsing libraries, PostgreSQL, a lightweight scheduler, FastAPI, Telegram Bot API, Docker, and automated tests. Exact libraries and versions require compatibility, licensing, maintenance, and cost review.

## Contracts and reliability
Each stage accepts versioned input and returns structured output, status, warnings, and provenance. Jobs are idempotent and safe to retry. Failures should be isolated per source/item. No stage may silently overwrite original evidence.

## Deployment
Initial topology may be one application worker, scheduler, PostgreSQL, and Telegram integration. Separate development, test, and production configuration. Record significant architecture decisions with context, options, and consequences. Do not add queues, vector databases, browser automation, cloud services, or paid AI APIs without demonstrated need.
