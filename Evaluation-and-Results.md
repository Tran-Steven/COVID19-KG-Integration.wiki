# Evaluation and Results

The evaluation examines whether the knowledge-graph verification system can generalize beyond development examples when assessing factual COVID-19 claims.

Evaluation focuses on several parts of the pipeline:

- factual claim extraction
- evidence-path routing
- verification-status assignment
- question-context handling
- response-level aggregation
- evidence-grounding confidence

The primary verification outcomes are:

```text
SUPPORTED
CONTRADICTED
INSUFFICIENT_EVIDENCE
NOT_VERIFIABLE_WITH_CURRENT_KG
```

The evaluation intentionally distinguishes missing evidence from contradictory evidence.

## Development vs. Holdout Evaluation

The project uses both development/regression cases and separate holdout benchmarks.

The development benchmark eventually reached:

```text
33 / 33
100%
```

However, those cases were repeatedly used during implementation.

As a result, the 100% development score is treated only as a regression result and is **not** used as an estimate of generalization.

Separate holdout sets were created at different stages of development.

These holdouts differ in composition, so their scores document system evolution rather than a controlled paired comparison across all stages.

## Evaluation Metrics

### Case Accuracy

Case accuracy is the primary metric.

For direct factual-claim cases, a case is counted as correct only when the expected verification route and expected verification status are both correct.

For response-level cases, correctness can additionally depend on:

```text
claim extraction
claim verification
question-context behavior
response aggregation
```

### Status Accuracy

Status accuracy measures whether each factual claim receives the expected verification outcome.

### Route Accuracy

Route accuracy measures whether the claim is directed to the expected evidence path.

Examples include:

```text
WHO structured evidence
WHO historical evidence
general KG retrieval
```

### Claim Extraction

Claim extraction is evaluated using:

```text
precision
recall
F1
```

### Response-Level Metrics

Response-level evaluation also measures:

```text
question-context behavior
response-summary status
grounding score
coverage ratio
```

## System Evolution

Four major holdout evaluations were performed during development.

| Evaluation | Cases | Case Accuracy | Status Accuracy | Route Accuracy | Claim Extraction F1 |
| --- | ---: | ---: | ---: | ---: | ---: |
| Initial holdout | 60 | 41.7% | 47.0% | 65.2% | 91.4% |
| Fresh 80-case holdout | 80 | 70.0% | 74.7% | 82.8% | 86.5% |
| Blind holdout v2 | 100 | 71.0% | 75.7% | 94.6% | 100.0% |
| Blind holdout v3 | 100 | **79.0%** | **82.4%** | **94.4%** | **94.7%** |

Approximate Wilson 95% confidence intervals for case accuracy were:

| Evaluation | Wilson 95% CI |
| --- | ---: |
| Initial holdout | 30.1%–54.3% |
| Fresh 80-case holdout | 59.2%–78.9% |
| Blind holdout v2 | 61.5%–79.0% |
| Blind holdout v3 | 70.0%–85.8% |

Because these benchmarks differ between stages, the confidence intervals describe uncertainty within each benchmark rather than proving that one stage is statistically superior to another.

## Initial 60-Case Holdout

The first holdout contained:

```text
60 cases
```

The system achieved:

```text
25 / 60 correct
41.7% case accuracy
```

Additional metrics were:

```text
47.0% status accuracy
65.2% route accuracy
91.4% claim extraction F1
```

This result revealed an important early limitation.

Claim extraction was already relatively strong, but the system frequently failed to interpret claims correctly or select the correct evidence path.

The result therefore suggested that the main bottleneck was not simply identifying factual statements.

## Fresh 80-Case Holdout

After improvements to:

```text
claim interpretation
historical verification
response handling
treatment semantics
```

a new 80-case holdout was evaluated.

Results:

```text
56 / 80 correct
70.0% case accuracy
74.7% status accuracy
82.8% route accuracy
86.5% claim extraction F1
```

This stage showed a substantial improvement in evidence routing and verification behavior.

After the result was examined and used to guide further development, this benchmark was no longer considered untouched.

## Blind Holdout v2

A new 100-case benchmark was later created after improvements to:

```text
deterministic semantic routing
origin qualifier handling
response claim extraction
```

First-run results:

```text
71 / 100 correct
71.0% case accuracy
75.7% status accuracy
94.6% route accuracy
100.0% claim extraction F1
```

The high route accuracy was especially informative.

The verifier usually selected the correct evidence domain, but verification-status accuracy remained substantially lower.

This suggested that the next major limitation was increasingly the interpretation of the proposition itself rather than broad evidence retrieval.

After this benchmark was evaluated and analyzed, it was also used for development and was no longer considered unseen.

## Blind Holdout v3

The final fresh holdout was created after the integration of semantic-verification fallbacks.

It contains:

```text
100 total cases
80 direct claim cases
20 response-level cases
```

The implementation was frozen before execution at:

```text
38a254667e92aa8bbffe9f0220b4d42f057240a4
```

The benchmark was separately committed before its first run at:

```text
f51534ee57ba21b7a08fbe2c4e176b1c8b13f7e4
```

Benchmark SHA-256:

```text
b2e9b2e93099cf34ad683e451520bcfb531ed84c8a5e4a7f17179aa785a40884
```

An automated overlap guard was used during benchmark creation to reject exact atomic-claim matches with prior evaluation sets.

## Blind v3 Results

The first untouched execution produced:

```text
79 / 100 correct
79.0% case accuracy
82.4% status accuracy
94.4% route accuracy
94.7% claim extraction F1
```

This is the project's strongest fresh holdout result.

## Blind v3 Category Results

| Category | Accuracy |
| --- | ---: |
| Cause | 62.5% |
| Claim extraction | 100.0% |
| Current risk | 100.0% |
| History | 75.0% |
| Long COVID | 100.0% |
| Multi-claim | 83.3% |
| Origin | 91.7% |
| Origin uncertainty | 100.0% |
| Question context | 50.0% |
| Scope | 75.0% |
| Time-sensitive | 100.0% |
| Transmission | 80.0% |
| Treatment | 62.5% |
| Vaccination | 80.0% |
| Variants | 62.5% |

These results show that performance varied substantially by semantic domain.

Origin interpretation improved considerably, while question-context, cause, treatment, and variant semantics remained more difficult.

## Response-Level Results

Response-level metrics across the major evaluation stages were:

| Evaluation | Question Context | Response Summary | Grounding Score | Coverage Ratio |
| --- | ---: | ---: | ---: | ---: |
| Initial holdout | 66.7% | 58.3% | 58.3% | 50.0% |
| Fresh 80-case holdout | 73.7% | 66.7% | 58.3% | 66.7% |
| Blind holdout v2 | 96.8% | 85.0% | 85.0% | 100.0% |
| Blind holdout v3 | 89.3% | 85.0% | 85.0% | 95.0% |

Blind v3 therefore achieved:

```text
85.0% response-summary accuracy
85.0% grounding-score accuracy
95.0% coverage-ratio accuracy
89.3% question-context accuracy
```

These results support evaluating responses at the claim level rather than assigning one factuality label to the complete response.

## Semantic Verification Ablation

After blind v3 had already been executed and inspected, a historical deterministic-only checkpoint was evaluated on the **same frozen blind-v3 benchmark**.

The deterministic checkpoint was:

```text
0a2f07cfe2a5b599c5a3662eb61967a272720c45
```

The final semantic-verification checkpoint was:

```text
38a254667e92aa8bbffe9f0220b4d42f057240a4
```

Because the benchmark was already known when the historical configuration was run, this experiment is a **retrospective paired ablation**, not a new blind evaluation.

## Ablation Results

| Metric | Deterministic | Semantic Verification | Difference |
| --- | ---: | ---: | ---: |
| Case accuracy | 53.0% | 79.0% | **+26.0 pp** |
| Status accuracy | 60.2% | 82.4% | **+22.2 pp** |
| Route accuracy | 84.3% | 94.4% | **+10.2 pp** |
| Claim extraction F1 | 94.7% | 94.7% | 0.0 pp |
| Response summary | 65.0% | 85.0% | **+20.0 pp** |
| Grounding score | 60.0% | 85.0% | **+25.0 pp** |
| Coverage ratio | 75.0% | 95.0% | **+20.0 pp** |

The unchanged claim-extraction F1 is important.

It indicates that the major improvement occurred after claim extraction, particularly in:

```text
semantic routing
proposition interpretation
verification-status assignment
```

## Paired Case Comparison

On the same 100 cases:

```text
Correct under both configurations:              52
Correct only with semantic verification:         27
Correct only with deterministic verification:    1
Incorrect under both configurations:             20
```

This produces:

```text
28 discordant cases
```

An exact two-sided McNemar test produced:

```text
p = 2.1606684e-07
```

This provides strong evidence that the two configurations differ on this specific fixed benchmark.

It should not be interpreted as proof of population-wide performance because the benchmark is internally authored and the comparison is retrospective.

## Ablation by Category

| Category | Deterministic | Semantic | Difference |
| --- | ---: | ---: | ---: |
| Multi-claim | 16.7% | 83.3% | +66.7 pp |
| Origin | 25.0% | 91.7% | +66.7 pp |
| Treatment | 0.0% | 62.5% | +62.5 pp |
| Cause | 12.5% | 62.5% | +50.0 pp |
| Claim extraction | 50.0% | 100.0% | +50.0 pp |
| Long COVID | 50.0% | 100.0% | +50.0 pp |
| Current risk | 83.3% | 100.0% | +16.7 pp |
| History | 75.0% | 75.0% | 0.0 pp |
| Origin uncertainty | 100.0% | 100.0% | 0.0 pp |
| Question context | 50.0% | 50.0% | 0.0 pp |
| Scope | 75.0% | 75.0% | 0.0 pp |
| Time-sensitive | 100.0% | 100.0% | 0.0 pp |
| Transmission | 80.0% | 80.0% | 0.0 pp |
| Variants | 62.5% | 62.5% | 0.0 pp |
| Vaccination | 90.0% | 80.0% | -10.0 pp |

The final semantic system was not better in every category.

Vaccination performance fell from:

```text
90.0%
```

to:

```text
80.0%
```

on this benchmark.

This reflects the fact that semantic generalization can introduce overgeneralization and scope errors even when overall performance improves.

## What the Ablation Measures

The comparison should be described as an ablation of the **integrated semantic-verification package**.

It is not an isolated comparison of:

```text
embeddings vs. no embeddings
```

The final configuration includes:

```text
embedding-based intent fallbacks
constrained cross-encoder reranking
proposition-level semantic handling
origin qualifier semantics
```

The measured improvement therefore belongs to the integrated semantic-verification system.

## Blind v3 Error Analysis

Blind v3 contained:

```text
21 failed cases
```

A post-hoc error analysis was performed only after the first-run score had been preserved.

The analysis did not alter the benchmark labels or the reported 79.0% result.

| Failure Type | Cases |
| --- | ---: |
| Negation or polarity | 4 |
| Proposition/entity mismatch | 3 |
| State-change polarity | 3 |
| Scope or domain overreach | 2 |
| Historical routing | 2 |
| Exclusivity or quantifier semantics | 1 |
| Treatment overclaim scope | 1 |
| Uncertainty entailment | 1 |
| Context-usage mismatch | 1 |
| Claim extraction | 1 |
| Contextual reference resolution | 1 |
| Certainty-overclaim semantics | 1 |

## Negation and Polarity

The largest error category involved preserving whether a proposition was positive or negative.

For example, the system could retrieve the correct treatment or vaccine relation while failing to preserve wording such as:

```text
no therapeutic use
no protection
does not transmit
```

This demonstrates the difference between finding relevant evidence and correctly interpreting the claim's logical polarity.

## Proposition and Entity Mismatch

Some claims referenced the correct relation type but the wrong entity.

For example, a causation claim could be correctly recognized as a COVID-19 cause question while failing to preserve the incorrect pathogen named in the claim.

This can result in relevant causal evidence being retrieved even though the proposition itself is wrong.

## State-Change Semantics

Variant-monitoring claims exposed another limitation.

Statements such as:

```text
is being monitored
```

and:

```text
is no longer being monitored
```

refer to the same general relation but opposite states.

Semantic similarity alone can therefore be insufficient for state-transition propositions.

## Scope Overreach

Some semantically similar but out-of-domain concepts were mapped into supported COVID-19 routes.

Examples included:

```text
influenza vaccine
Bluetooth-related transmission
```

These errors show that semantic similarity must remain constrained by entity and domain compatibility.

## Contextual References

Some response claims depend heavily on the preceding user question.

Examples include pronouns or references such as:

```text
it
this treatment
that condition
```

Context resolution remains an important challenge for verifying realistic conversational responses.

## Confidence Analysis

Mean evidence-grounding confidence across stages was:

| Evaluation | Correct Status | Incorrect Status |
| --- | ---: | ---: |
| Initial holdout | 0.816 | 0.484 |
| Fresh 80-case holdout | 0.797 | 0.529 |
| Blind holdout v2 | 0.857 | 0.697 |
| Blind holdout v3 | 0.877 | 0.835 |

Earlier evaluations showed a relatively large separation between confidence for correct and incorrect decisions.

On blind v3, however:

```text
correct mean confidence:   0.877
incorrect mean confidence: 0.835
```

The difference is small.

This means the current confidence heuristic is poor at detecting many semantic verification failures.

A result can have:

```text
strong provenance
good evidence coverage
high entity-link confidence
consistent retrieved evidence
```

while still misinterpreting the proposition.

For this reason, confidence is treated only as an **evidence-grounding score**.

It is not calibrated as:

```text
probability the claim is true
```

or:

```text
probability the verification decision is correct
```

## Evaluation Limitations

The evaluation has several important limitations.

### Internally Authored Benchmarks

All benchmarks were created by the project authors.

They were designed to test intended system capabilities and are not independent third-party evaluations.

### Benchmark Size

The final holdout contains only:

```text
100 cases
```

This is sufficient to reveal meaningful failure patterns but is not enough to establish production-level reliability across all possible COVID-19 questions.

### Different Holdouts Across Development

The progression:

```text
41.7%
70.0%
71.0%
79.0%
```

uses different holdout sets.

These values document system evolution but should not be interpreted as a controlled paired experiment.

The paired deterministic-versus-semantic ablation is the appropriate same-benchmark comparison.

### Limited Knowledge-Graph Coverage

The graph intentionally represents a constrained set of evidence.

Therefore:

```text
INSUFFICIENT_EVIDENCE
```

and:

```text
NOT_VERIFIABLE_WITH_CURRENT_KG
```

are sometimes correct system outcomes rather than failures.

### No User Study

The project does not currently include:

```text
user satisfaction testing
thumbs-up/down evaluation
clinical expert usability evaluation
trust calibration study
```

The evaluation measures system verification behavior rather than human trust or usability.

### Confidence Is Uncalibrated

The confidence heuristic has not been calibrated against empirical correctness.

Its interpretation is limited to evidence-grounding characteristics.

## Summary

The evaluation shows that the project improved substantially from its early deterministic verification architecture.

The strongest fresh holdout result was:

```text
79.0% case accuracy
82.4% verification-status accuracy
94.4% evidence-route accuracy
94.7% claim-extraction F1
```

The retrospective paired ablation showed:

```text
53.0% -> 79.0%
```

case accuracy when comparing the historical deterministic configuration with the final integrated semantic-verification configuration on the same benchmark.

The remaining errors are concentrated less in broad evidence retrieval and more in fine-grained semantic problems such as:

```text
negation
entity identity
state changes
quantifiers
scope
contextual references
uncertainty
```

This suggests that future gains are likely to depend more on stronger proposition-level reasoning and contextual interpretation than on simply expanding evidence retrieval.

## Related Wiki Pages

- [System Architecture](System-Architecture)
- [Knowledge Graph Construction](Knowledge-Graph-Construction)
- [Verification Pipeline](Verification-Pipeline)
- [Reproducibility](Reproducibility)
- [Limitations and Future Work](Limitations-and-Future-Work)