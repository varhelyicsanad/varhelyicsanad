# AI Visibility and Entity Engineering in Hungary: An Empirical Study of Generative Search, Recommendation Stability, and Source Attribution Across Seven AI Systems

**Csanád Várhelyi (Várhelyi Csanád)**

Independent applied AI researcher, AI visibility consultant and web developer · Hungary

[ORCID 0009-0006-7599-3731](https://orcid.org/0009-0006-7599-3731) · [Author website](https://www.varhelyicsanad.hu/) · [WikiAI author profile](https://www.wikiai.hu/szakertok/varhelyi-csanad/) · [Magyar összefoglaló](README.hu.md) · [Publication index](../README.md)

**Original research report:** [DOI 10.5281/zenodo.24680066](https://doi.org/10.5281/zenodo.24680066) · [Zenodo record and original report](https://zenodo.org/records/24680066)

| Bibliographic field | Value |
| --- | --- |
| Project | Hungarian AI Visibility & LLM Benchmark 2026 |
| Document type | Independent exploratory empirical research report and applied methodological study |
| Version | 3.0 — data-minimized English research edition |
| Publication date | 2026-11-30 |
| Observation date and time | 2026-11-29, 11:46–20:00 CET (UTC+01:00) |
| Observation site | Hajdúszoboszló, Hajdú-Bihar County, Hungary |
| Research subject | Professional and service-provider search intents in Hungary |
| Language | English (US); 24 Hungarian and 2 English original queries |
| Publication project | [WikiAI.hu](https://www.wikiai.hu/) |
| License of the report | CC BY 4.0 for content the author has the right to license |
| Review status | Independent scientific peer review not performed |
| Author involvement | Disclosed conflict of interest (COI); author works in the field studied |

This GitHub page documents the published report. The DOI and original Zenodo record are the bibliographic reference points; this is not a new report version, separate DOI, or independent evaluation. The [full Hungarian web edition](https://www.wikiai.hu/ai-lathatosag-ai-seo-entitasmernokseg-magyarorszag-2026/) shares the underlying research data version and has no separate DOI.

## Abstract

Reproduced from the version 3.0 English research manuscript (p. 3).

**Objective.** Entity appearances, source attribution, and response verifiability in generative search are distinct measurement constructs. This study examines service-provider queries in the Hungarian market for AI SEO, generative engine optimization (GEO), answer engine optimization (AEO), AI optimization (AIO), large language model optimization (LLMO), and entity engineering, and proposes an applied AI visibility audit framework.

**Methods.** On November 29, 2026, an exploratory study conducted in Hajdúszoboszló, Hungary, recorded 182 baseline query–system observations (147 individual-focused and 35 organization-focused) across seven user-facing AI systems using 26 fixed queries, together with eight separate repetitions of Q1. The analysis uses observed name lists, list positions, and displayed candidate source URLs; the author's involvement is disclosed separately.

**Results.** The baseline contains 832 list entries, 146 individual and 64 organizational name forms, 711 candidate URLs, 310 hostnames, and 1,537 run–URL associations. Mean cross-system Jaccard similarity was 18.8% across 395 individual-list pairs and 12.6% across 105 organizational-list pairs; the corresponding query-level means were 19.4% and 12.6%. Across four Q1 repetitions per system, within-system name-set similarity was 81.1% for ChatGPT and 28.6% for Gemini; URL-set similarity was 49.3% and 10.5%, respectively. At least one candidate URL was documented in 170 of 182 baseline runs (93.4%). The author case study records 119/147 list appearances (81.0%) and a target-entity-adapted mean reciprocal list position of 0.5409. At least one of the two author-associated websites also appeared among the sources in 102/119 of those runs.

**Conclusions and limitations.** The observed differences motivate multidimensional, repeated measurement. Drawing on information retrieval, Hungarian-language entity resolution, retrieval-augmented generation (RAG), and Semantic Web research, the report defines four readiness dimensions and eight technical audit areas. The one-day, purposive sample and limited repetitions do not establish a national ranking, causal optimization effects, or professional suitability. Technical and claim-level source validation remain subjects of further research.

**Keywords:** AI visibility; AI SEO; generative engine optimization (GEO); answer engine optimization (AEO); AI optimization (AIO); large language model optimization (LLMO); entity engineering; entity resolution; LLM-first web architecture; retrieval-augmented generation (RAG); information retrieval; knowledge graphs; JSON-LD; Hungary; AI visibility audit.

## Research design at a glance

| Parameter | Recorded value |
| --- | ---: |
| Fixed queries | 26 |
| User-facing AI systems | 7 |
| Baseline query–system run slots | 182 |
| Individual-focused run slots | 147 |
| Organization-focused run slots | 35 |
| Additional Q1 repetition runs | 8 |
| Total documented run slots (baseline + separate repetitions) | 190 |

Systems: ChatGPT, Google Gemini, Meta AI, Claude, DeepSeek, Microsoft Copilot, Google AI Mode. Recorded interface labels and data collection rules are documented in [methodology.md](methodology.md). These are user-interface observations, not verified internal model configurations.

## Selected reported findings

| Metric | Result | Interpretation |
| --- | --- | --- |
| Cross-system mean Jaccard similarity, individual lists | 18.8% | Mean of 395 comparable individual-list pairs |
| Cross-system mean Jaccard similarity, organization lists | 12.6% | Mean of 105 organization-list pairs |
| Within-system Q1 name-set similarity | ChatGPT 81.1%; Gemini 28.6% | Four supplementary repetitions per system |
| Within-system Q1 URL-set similarity | ChatGPT 49.3%; Gemini 10.5% | Separate supplementary repetition sample |
| Candidate source URL coverage | 170/182 (93.4%) | URL presence; not independent claim verification |

The author case study is separate: 119/147 list appearances (81.0%), target-entity-adapted MRR 0.5409, and either of two author-associated website hostnames appearing in 102/119 author-appearance runs. These are sample-specific descriptive results, not professional qualifications, endorsements or national ranks.

See [aggregate-results.json](aggregate-results.json) and [aggregate-results.csv](aggregate-results.csv) for a selected transcription of published aggregate metrics. No new measurements were conducted for this repository page.

## Contribution: applied AI visibility audit framework

The report proposes the **WikiAI AI Visibility and Entity Engineering Audit Framework, v1.0**, with four independently assessable dimensions: technical accessibility, semantic interpretability, source-based corroboration, and empirical AI visibility. Eight technical areas cover HTTP/access, crawlers, semantic HTML, structured data, stable @id values, entity types, external relationships, and consistency. See [audit-framework.md](audit-framework.md).

## Data availability and limitations

The original public edition contains the 26-query bank, publishable aggregate tables, formal metric definitions, technical examples, and the disclosed author case study. Detailed third-party name lists, full answer texts and reidentifiable name–URL mappings remain restricted. The original report distinguishes rerunning the protocol from fully recomputing the original sample.

This folder includes only selected published aggregate metrics and explanatory documentation; it does not redistribute the full manuscript, restricted records or the separate companion data package. The availability of that package must be verified against its actual deposit. A one-day purposive sample cannot establish causal optimization effects, representative national rankings, permanent recommendation rates or professional suitability.

## Cite the report

Várhelyi, C. (2026). AI Visibility and Entity Engineering in Hungary: An Empirical Study of Generative Search, Recommendation Stability, and Source Attribution Across Seven AI Systems (Version 3.0, research report). Hungarian AI Visibility & LLM Benchmark 2026. Zenodo. https://doi.org/10.5281/zenodo.24680066

[Download-style BibTeX text](citation.bib) · [CSL JSON](citation.json) · [Schema.org Report JSON-LD](publication.jsonld)

## Related author-maintained publications

- [Full Hungarian research edition — WikiAI.hu](https://www.wikiai.hu/ai-lathatosag-ai-seo-entitasmernokseg-magyarorszag-2026/)
- [AI Visibility and Entity Engineering: What 182 Observations Across 7 AI Systems Reveal About Generative Search — DEV Community](https://dev.to/varhelyicsanad/ai-visibility-and-entity-engineering-what-182-observations-across-7-ai-systems-reveal-about-2h67)
- [Engineering Machine-Readable Digital Identities: JSON-LD, Knowledge Graphs and AI Visibility in Generative Search — Hashnode](https://varhelyicsanad.hashnode.dev/engineering-machine-readable-digital-identities-json-ld-knowledge-graphs-and-ai-visibility-in-generative-search)

These articles are related author publications, not independent evidence or additional observations in the November 29 dataset.

## Source and revision note

The text and values here are based on the 58-page version 3.0 English research manuscript (metadata and abstract pp. 2–3, methods pp. 10–12, author case study pp. 33–35, framework pp. 35–37, validity and ethics pp. 40–41, data availability and citation pp. 45–46) and the author's DOI-identified publication record as documented in the linked Hungarian edition. The manuscript predates DOI assignment; the DOI is taken from the published bibliographic record documented by the author. For the authoritative released document, use the Zenodo link. This repository page is author-maintained and was prepared with generative AI assistance.

Documentation updated: 2026-11-30.
