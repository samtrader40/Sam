# Data Validation and Verification Policy

## Principles
Validation checks structure and plausibility; verification checks whether claims are supported by credible evidence. They are not interchangeable. AI confidence is never a substitute for evidence.

## Validation layers
- Schema: required types, lengths, enumerations, and stable IDs.
- URL: valid scheme, canonicalization, redirects, and domain consistency.
- Dates: parseability, date-type distinction, timezone, and chronology.
- Completeness: mandatory fields by item type.
- Consistency: compare deadlines, locations, organization names, and dates across evidence.
- Freshness: detect expired opportunities and stale pages.
- Provenance: every factual claim presented as verified links to supporting evidence.

## Verification states
unverified, machine_checked, corroborated, human_verified, conflicted, rejected, expired, withdrawn. Every transition records actor, timestamp, reason, and evidence.

## Evidence policy
For opportunities, prioritize official call/provider pages; for research, the paper, journal, repository, or institution; for policy, official legal/institutional text. Independent sources may corroborate but do not override primary evidence without a documented reason.

## Confidence
Store source reliability, extraction confidence, and claim verification separately. High extraction confidence can coexist with low factual confidence. Unknown and conflicting information must remain explicit. Never invent eligibility, funding, deadlines, locations, or organizers.

## Human review triggers
Conflicting deadlines/eligibility; unclear source authority; high-impact policy or health claims; uncertain duplicate merges; consequential alerts; suspected misinformation; low-confidence extraction.

## Publication gate
Automatic publication is permitted only when item-specific mandatory fields, traceable primary evidence or approved exception, freshness, and duplicate checks pass and no critical conflict remains. Otherwise hold for review.

## Corrections
Preserve old/new values, evidence, editor, and timestamp. Material source changes or withdrawals require status updates and correction notices where appropriate.
