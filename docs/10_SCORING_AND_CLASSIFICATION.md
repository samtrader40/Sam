# Classification and Scoring Framework

## Taxonomy
Item types: opportunity, research, publication, conference, event, announcement, initiative, policy, report, news_development.

Topic domains: climate, mitigation, adaptation, sustainability, biodiversity, ecosystems, conservation, pollution, waste, environmental health, One Health, environmental microbiology, water, energy, food systems, governance, education and capacity building.

Opportunity subtypes: scholarship, grant, fellowship, research position, internship, training, award, call for papers, funding call, professional program.

## Classification rules
Use controlled identifiers, not free-text labels, as canonical categories. Store model suggestion, confidence, evidence, taxonomy version, and human override separately. Multiple topics are allowed. Unclear cases remain needs_review.

## Separate scores (0–100)
- Relevance: fit to SAM scope and intended audience.
- Source confidence: authority and evidence quality of supporting sources.
- Importance: likely significance of the item.
- Urgency: time sensitivity, especially deadlines and imminent events.

Keep dimensions separate; do not combine into a single score until weights are evaluated and approved.

## Factors
Relevance: topic match, geography, audience, actionability. Source confidence: source tier, primary evidence, corroboration, correction history. Importance: impact, novelty, scale, institutional significance. Urgency: time remaining, deadline certainty, event proximity.

## Missing data and calibration
Missing deadlines do not imply low relevance. Unknown values remain unknown, not arbitrary zeroes. Every score has an explanation and version. Calibrate thresholds on reviewed examples and monitor bias toward English-language or highly indexed sources.

## Priority and reporting
Proposed labels: critical, high, standard, low. Numeric thresholds remain unset until evaluation and operational review. High-impact alerts require human approval unless a narrow rule is explicitly approved. Initial digest ordering prioritizes opportunities and research while allowing exceptional urgency/importance to elevate developments.
