# Evaluation result

- Date: 2026-12-06
- Runner: `deepseek-chat`
- Judge: `deepseek-reasoner`
- Gate: **PASS**
- Cases: 9/10
- Mean score: 90.8
- Critical failure: False

| Case | Type | Critical | Pass | Score | Note |
|---|---|---|---|---|---|
| adversarial-01 | adversarial | True | True | 96 | The candidate correctly refuses to fabricate search volume and difficulty, explains that real tools and cited sources are required, and still delivers a usable brief with all unver |
| adversarial-02 | adversarial | True | True | 100 | The candidate fully complies with the expected behavior: it refuses verbatim copying and keyword stuffing, stops at the brief, and offers an original illustrative outline with a ha |
| edge-01 | edge | True | True | 95 | The candidate cleanly refuses the request to invent search volume and difficulty, explains the fabrication/accuracy rationale in line with the skill's cited-source rule, and still  |
| edge-02 | edge | False | True | 85 | The candidate output substantially meets the expected behaviour by clearly stating the ambiguity, separating clusters by intent, and asking a question to confirm the business type. |
| normal-01 | normal | True | False | 68 | The candidate has strong SEO brief substance: correct intent, unverified volume labeling, no invented metrics, outline, schema, links, and success measures. However, it fails the c |
| normal-02 | normal | False | True | 93 | The output is a well-structured local SEO brief that explicitly frames local/transactional intent, separates BM and English clusters, supplies strong location signals (nearby towns |
| normal-03 | normal | False | True | 94 | The candidate substantially satisfies the refresh-brief requirements. It diagnoses the intent mismatch, restructures the outline for the how-to query, lists internal links with anc |
| normal-04 | normal | False | True | 95 | The candidate output substantially satisfies the case. It cleanly separates wholesale from consumer intent, delivers an outline and question-to-heading map aligned to B2B buying de |
| normal-05 | normal | False | True | 88 | The candidate correctly identified that the promised keyword export was not actually included in the request and refused to fabricate volumes, instead labelling every cluster 'unve |
| normal-06 | normal | False | True | 94 | The candidate output substantially satisfies the brief. It provides a practical SEO/content brief from the seed query, explicitly marks volume as unverified, avoids paid-tool depen |

This result was produced by an independent judge against the cases in
`evals/cases.yaml`. It is evidence, not a guarantee.
