# Methods and reproducibility | Version 3.0 report documentation

Source: [AI Visibility and Entity Engineering in Hungary: An Empirical Study of Generative Search, Recommendation Stability, and Source Attribution Across Seven AI Systems](https://doi.org/10.5281/zenodo.24680066), Sections 3, 5, 6, 9, 11–12 and Appendices A–D. This page summarizes the reported method; it is not a new protocol run or preregistration.

## Design

The observation period was November 29, 2026, 11:46–20:00 CET, in Hajdúszoboszló, Hungary. The fixed query bank contains 26 queries (24 Hungarian, 2 English), including 21 individual-focused and 5 organization-focused queries. One baseline run slot per query–system pair yields 182 slots: 147 individual and 35 organizational. Listless responses remain in the denominator. The 8 additional Q1 repetitions (4 ChatGPT and 4 Gemini) form a separate dataset.

## Observed interface labels

| User-facing interface | Recorded model/mode label | Baseline run slots |
| --- | --- | ---: |
| ChatGPT | GPT 6.2 Extra | 26 |
| Google Gemini | Hydrogen | 26 |
| Meta AI | Muse Spark 1.3 | 26 |
| Claude | Haiku 5.5 Medium, free version | 26 |
| DeepSeek | V4.1-Flash-1017 | 26 |
| Microsoft Copilot | GPT-5 | 26 |
| Google AI Mode | Carbon | 26 |

These labels reproduce Table 6 of the author's measurement documentation, not verified internal model versions, API configurations or routing. The report documents macOS/iOS, Chrome version 158.0.8127.38, device-level location services and session precautions; actual platform handling of context and location is unknown.

## Collection and coding

1. Preserve original query wording, identifiers and language. The exact bank is in Appendix A of the report.
2. Minimize carryover and account personalization; use separate chats where possible. Record interface search/context indicators.
3. Preserve observed responses, primary list order, name forms, displayed URLs and flags.
4. Separate individual and organization lists; do not double-count a repeated name within one run. Name-form normalization does not constitute validated identity resolution.
5. Calculate appearance, positions, set similarity and candidate URL coverage. Report baseline and repetition samples separately.
6. Disclose the author case study and restrict identified third-party records.

Run IDs follow SYSTEM–QUERY ID–LANGUAGE, e.g. CHATGPT-Q1-HU. Supplementary repetition suffixes are R1–R4.

## Metric interpretation

- Set similarity: Jaccard J(A,B) = |A ∩ B| / |A ∪ B|. A pooled mean across comparable list pairs differs from a query-level mean. Consult Section 3 for missing-output and sensitivity rules.
- Candidate URL coverage: run slots with at least one displayed candidate URL divided by all baseline run slots (170/182). This is not a citation-support or source-accuracy measure.
- Target-entity-adapted mean reciprocal list position: average of 1/rank for appearances and zero for absence across the defined slots. This is not a conventional information-retrieval relevance ranking benchmark or professional ranking.
- Repetition similarity: separate Q1 name- and URL-set comparisons across four supplementary runs per system. Do not mix these with the baseline.
- Co-occurrence: name appearance and author-associated hostnames in the same recorded output; does not establish causal contribution or independent corroboration.

## Reproducibility and restricted data

The original report distinguishes methodological replication (rerun fixed queries and protocol) from exact recomputation (requires original coded records). Appendix A gives the exact query bank; Sections 3 and 12 and Appendices B–D give metric definitions, public aggregates and examples. Restricted original responses, third-party name lists and reidentifiable name–URL mappings are not included here.

The original manuscript describes a possible companion package. Its actual deposit and contents should be checked at the [Zenodo record](https://zenodo.org/records/24680066); this repository does not claim that package is available. The [selected aggregate export](aggregate-results.json) is a transcription, not a raw dataset or a new DOI deposit.

## Validity

A one-day purposive sample cannot establish nationwide professional rankings, persistent recommendation probabilities, causal effects, service quality, or statistical significance. Geographic and linguistic effects, retrieval configuration, session conditions and publication feedback are not isolated. Claim-level validation, controlled interventions, multisite comparisons and independent review remain proposed future work (Section 11).

Author involvement is disclosed. Review the [original report](https://doi.org/10.5281/zenodo.24680066) before using or extending its results.
