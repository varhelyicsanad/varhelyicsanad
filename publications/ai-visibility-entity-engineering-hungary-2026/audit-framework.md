# WikiAI AI Visibility and Entity Engineering Audit Framework, v1.0

Developed by Csanád Várhelyi. Source: [original research report, version 3.0](https://doi.org/10.5281/zenodo.24680066), Section 10, especially Tables 47–49 (pp. 35–37). This is an applied diagnostic framework, not a formal standard, independent certification, or proof of optimization effects.

## Four independently assessable readiness dimensions

| Dimension | Central question | Evidence |
| --- | --- | --- |
| D1 — Technical accessibility | Is content accessible, discoverable and processable? | HTTP, canonical, indexability, rendering, crawler access |
| D2 — Semantic interpretability | Are entities and their relationships clearly distinguished? | HTML, Schema.org, JSON-LD, @id, types and content correspondence |
| D3 — Source-based corroboration | Are relevant claims and identifiers verifiable? | Primary, official and independent sources; evidence status |
| D4 — Empirical AI visibility | Do the entity and source appear in documented AI answers? | Fixed queries, platforms, repetitions, accuracy and similarity |

These are separate dimensions, not successive maturity levels or an arbitrarily weighted score.

## Eight technical audit areas

| Code | Area | Inspection and acceptance evidence |
| --- | --- | --- |
| EE-01 | Technical access | HTTP, redirects, content type, canonical, noindex and sitemap; accessible URL, coherent indexation intent, archived response and time |
| EE-02 | Crawlers | robots.txt, search/training agent policies, server/CDN barriers; policy implementation and observed retrieval assessed separately |
| EE-03 | Semantic HTML | Initial HTML, rendered DOM, main content, headings and links; essential content accessible to people and machines |
| EE-04 | Structured data | JSON-LD syntax, vocabulary types/properties, independent validation; valid code and appropriate semantics |
| EE-05 | @id | Stable unique IDs, reference resolution and collisions; distinct entities have distinct identifiers |
| EE-06 | Entity types | Person, Organization, Service, Product, SoftwareApplication, WebPage and Article; role and legal/entity boundaries accurately represented |
| EE-07 | External relationships | sameAs, ORCID, DOI and public records; identity, documents and authorship kept distinct |
| EE-08 | Consistency | Visible content, structured data, public records and temporal validity; document gaps and contradictions |

## Evidence and status

Use the report's five statuses: meets criterion, partially meets criterion, does not meet criterion, not applicable (justify), and undetermined. Each inspection should record URL, time, entity type, method, evidence, status, significance, remediation, responsible party and acceptance test. A homepage inspection does not establish the condition of an entire website.

## Repeatable applied workflow

Define entity and objective, version the query bank, select relevant interfaces, repeat queries, record environment, code distinct outcomes, perform EE-01–EE-08, verify claims against sources, aggregate with explicit denominators, and reassess under comparable conditions after remediation. The report suggests at least three relevant interfaces and a starting point of at least three runs per query/system for an exploratory audit; this is professional guidance, not a validated minimum or guarantee.

The technical criteria are proposed inspection requirements, not a report of eight successfully completed tests on a specific site. Search indexation, source inclusion and AI recommendations require separate evidence.
