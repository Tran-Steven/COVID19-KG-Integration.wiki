# Limitations and Future Work

COVID19-KG-Integration demonstrates that provenance-aware knowledge-graph evidence can support structured verification of factual COVID-19 claims, but the current system remains a research prototype.

The final evaluation shows that broad evidence routing is relatively strong, while many remaining failures occur during fine-grained semantic interpretation.

The major limitations and future directions are summarized below.

## Internally Authored Benchmarks

The project's evaluation benchmarks were created by the project authors.

Later holdouts were separated from development cases and frozen before first execution, but they were still designed with knowledge of:

```text
the intended verification domains
the four-status taxonomy
the system architecture
the available evidence
```

As a result, the reported performance should not be interpreted as independent external validation.

The final blind-v3 benchmark produced:

```text
79.0% case accuracy
82.4% verification-status accuracy
94.4% evidence-route accuracy
```

These results provide evidence of generalization beyond development examples, but not production-level reliability.

### Future Work

A stronger evaluation should use:

- independently authored claims
- real-world LLM responses
- multiple annotators
- domain-expert review
- inter-annotator agreement
- external benchmark construction

An ideal future benchmark would be created without access to the implementation details of the verifier.

## Benchmark Size

The final holdout contains:

```text
100 cases
```

This is enough to reveal recurring failure patterns, but it is small relative to the possible range of COVID-19 claims.

Several category-level results are based on only a small number of examples.

For example, a category showing:

```text
100%
```

does not imply perfect real-world performance if that category contains only a few benchmark cases.

### Future Work

Future evaluation should substantially increase the number and diversity of cases across:

```text
treatment
vaccination
transmission
Long COVID
variants
history
origin
current risk
out-of-scope claims
multi-claim responses
context-dependent responses
```

## Different Holdouts Across Development

The progression:

```text
41.7%
70.0%
71.0%
79.0%
```

documents system evolution across different holdout sets.

These values do not come from repeatedly testing every system version on one unchanged benchmark.

They therefore should not be interpreted as a controlled paired comparison.

The retrospective deterministic-versus-semantic ablation is different because both configurations were evaluated on the same frozen blind-v3 cases.

## Retrospective Ablation

The historical deterministic checkpoint was evaluated on blind v3 only after the final semantic system had already been run and analyzed on that benchmark.

The comparison:

```text
53.0% deterministic
79.0% semantic verification
```

is therefore a retrospective paired ablation.

It is useful for comparing two fixed configurations on the same cases, but it is not a second blind evaluation.

The exact two-sided McNemar result:

```text
p = 2.1606684e-07
```

describes the difference between those two configurations on this specific benchmark.

It should not be interpreted as proving population-wide superiority.

## Semantic Package Is Not a Single-Component Ablation

The final semantic system includes more than one new component.

It contains:

```text
embedding-based intent fallbacks
constrained cross-encoder reranking
proposition-level semantic logic
origin qualifier handling
```

Therefore, the increase from:

```text
53.0% -> 79.0%
```

should be attributed to the integrated semantic-verification package rather than to the embedding model alone.

### Future Work

A stricter controlled ablation could compare:

```text
rules only

rules
+ embeddings

rules
+ embeddings
+ reranking

rules
+ embeddings
+ reranking
+ proposition-level semantics
```

This would make it possible to estimate the contribution of each layer independently.

## Knowledge-Graph Completeness

The graph intentionally represents a limited set of authoritative COVID-19 evidence.

It does not attempt to encode all biomedical or public-health knowledge.

As a result, some claims correctly receive:

```text
INSUFFICIENT_EVIDENCE
```

or:

```text
NOT_VERIFIABLE_WITH_CURRENT_KG
```

These statuses do not necessarily mean that the claim is false or unknowable.

They mean that the current graph does not contain enough structured evidence to resolve the proposition.

This distinction is a core design principle of the project.

## Evidence Is Not an Oracle

The knowledge graph should not be interpreted as ground truth simply because it contains authoritative sources.

The graph represents:

```text
selected evidence
source interpretations
structured relationships
source-specific metadata
```

A verifier can still fail even when the retrieved evidence itself is correct.

For example, the system may retrieve the correct vaccine relationship but misinterpret whether the input claim is negated.

The graph can therefore be correct while the final verification decision is wrong.

## Source Interpretation

Transforming heterogeneous sources into graph relationships requires project-specific modeling decisions.

One example is ChEMBL.

The project maps:

```text
Phase 4
-> biolink:treats
```

while lower phases are represented as:

```text
biolink:in_clinical_trials_for
```

or:

```text
biolink:studied_to_treat
```

This mapping is useful for the project's verification model, but it should not be interpreted as an independent medical conclusion that clinical phase alone proves efficacy.

Similar care is required whenever source documents are converted into semantic graph relations.

### Future Work

Future versions could make source-to-predicate mappings even more explicit and machine-readable, including:

```text
mapping rationale
source field
transformation rule
confidence in mapping
version
```

## Negation and Polarity

Negation remains one of the largest semantic weaknesses.

A statement such as:

```text
Remdesivir is used to treat COVID-19.
```

and:

```text
Remdesivir has no therapeutic use for COVID-19.
```

may be semantically close in embedding space while expressing opposite propositions.

Blind-v3 error analysis identified several failures involving:

```text
no
not
cannot
does not
```

The system can retrieve the correct relation while failing to preserve the claim's polarity.

### Future Work

Claims should be normalized into explicit proposition structures containing fields such as:

```text
subject
predicate
object
polarity
```

Verification could then compare polarity directly instead of relying primarily on semantic similarity.

## Quantifiers and Exclusivity

Words such as:

```text
only
always
never
all
none
completely
```

can substantially change the truth conditions of a claim.

For example:

```text
Vaccines reduce the risk of severe COVID-19.
```

is different from:

```text
Vaccines completely prevent all COVID-19 infections.
```

The current semantic pipeline does not fully model these logical distinctions.

### Future Work

Future proposition representation should include:

```text
quantifiers
exclusivity
universality
degree
scope
```

before evidence comparison.

## State Changes

Some facts represent changing states rather than static relationships.

Variant monitoring is an example.

These statements are not equivalent:

```text
Variant X is being monitored.
```

```text
Variant X is no longer being monitored.
```

Both may be semantically similar because they contain the same entity and relation vocabulary.

Blind-v3 failures showed that the current verifier can confuse positive state and state termination.

### Future Work

Temporal and state-transition relations could explicitly encode concepts such as:

```text
started
active
ended
removed
superseded
```

rather than treating every state as a static relation.

## Entity Identity

Some failures occur when the correct relation is recognized but the wrong entity is preserved.

For example, the system may correctly identify a claim as:

```text
COVID-19 causation
```

while failing to detect that the claim names an incorrect pathogen.

Recognizing the predicate:

```text
causes
```

is not enough.

The verifier must also compare the claimed subject and object with the subject and object in the evidence.

### Future Work

Semantic verification should become more explicitly entity-aware.

A normalized proposition could contain:

```text
subject ID
predicate
object ID
```

and require entity compatibility before semantic entailment is accepted.

## Scope and Domain Overreach

Semantic matching improves tolerance for linguistic variation, but it can also overgeneralize.

The paired ablation included a deterministic-only win involving an influenza vaccine claim that the semantic system incorrectly mapped into the COVID-19 vaccination domain.

Similar errors can occur when unrelated concepts are semantically close to modeled COVID-19 relations.

### Future Work

Semantic routing should enforce stronger compatibility checks using:

```text
entity type
canonical identifier
domain
relation constraints
source-specific scope
```

before accepting a semantic match.

## Contextual Reference Resolution

Natural LLM responses frequently use context-dependent expressions such as:

```text
it
this treatment
that condition
the virus
this vaccine
```

The current system can retry a claim using the original user question as additional context.

This improves verification, but it is not a general coreference-resolution system.

Question-context accuracy remained imperfect in the final benchmark.

### Future Work

Possible improvements include:

```text
coreference resolution
conversation-level entity tracking
discourse-state tracking
explicit antecedent linking
```

This would allow claims to be interpreted using the full conversation rather than a simple question-text retry.

## Temporal Evidence

Some COVID-19 facts change over time.

Examples include:

```text
variant monitoring
public-health risk assessments
vaccination recommendations
```

The current system includes source dates and applies recency logic to some explicitly temporal relations, but the graph is not a fully versioned temporal knowledge graph.

### Future Work

A stronger temporal architecture could represent:

```text
valid_from
valid_until
superseded_by
retrieved_at
source_version
```

This would allow the verifier to answer not only:

```text
What is true now?
```

but also:

```text
What was the official assessment at a specific point in time?
```

## Continuous Source Updates

The current graph can be rebuilt from WHO, ChEMBL, and Monarch data, but source refreshing is user-triggered.

A production system would need automated monitoring and refresh behavior.

### Future Work

Possible improvements include:

```text
scheduled source refresh
change detection
source-version comparison
automatic re-ingestion
graph migration
evaluation after updates
```

Any automated update pipeline should preserve historical versions rather than silently replacing prior evidence.

## Confidence Calibration

The current confidence score measures characteristics of the evidence-grounding process.

It combines:

```text
evidence coverage
provenance completeness
relation certainty
entity-link certainty
evidence agreement
source diversity
recency
```

It is explicitly:

```text
calibrated: false
```

Blind-v3 results showed why this distinction matters.

Mean confidence was approximately:

```text
0.877 for correct verification statuses
0.835 for incorrect verification statuses
```

The difference is small.

A verifier can retrieve strong, authoritative, well-provenanced evidence while still misinterpreting the proposition.

Therefore, the current confidence score should not be interpreted as:

```text
probability the claim is true
```

or:

```text
probability the verifier is correct
```

### Future Work

Confidence should ideally be separated into at least two quantities:

```text
Evidence Quality
```

and:

```text
Semantic Decision Confidence
```

These could then be calibrated independently against a larger external benchmark.

## Natural-Language Inference

The current semantic layer uses embeddings, constrained reranking, and specialized proposition logic.

It does not use a general natural-language inference model for final evidence comparison.

### Future Work

A future architecture could use a dedicated entailment model to classify the relationship between:

```text
retrieved source-backed evidence
```

and:

```text
normalized factual claim
```

into outcomes such as:

```text
entails
contradicts
neutral
```

The model should remain constrained by retrieved evidence.

It should not substitute its own parametric knowledge for the knowledge graph.

## Structured Proposition Representation

The most important future technical direction is likely a more explicit representation of the proposition being verified.

Instead of treating a claim mostly as:

```text
text
entities
relation
semantic class
```

the system could construct something closer to:

```text
subject
predicate
object
polarity
modality
quantifiers
temporal qualifiers
epistemic qualifiers
scope
```

For example:

```text
A laboratory-related origin cannot currently be ruled out.
```

could explicitly represent:

```text
subject:
laboratory-related origin

predicate:
possible_origin_of

object:
SARS-CoV-2

polarity:
positive

modality:
possible

epistemic status:
unproven

certainty:
uncertain
```

This would make verification less dependent on raw semantic similarity.

## Additional Authoritative Sources

The current graph uses WHO, ChEMBL, and Monarch as its primary sources.

Future versions could expand coverage using additional high-quality sources where the semantics and provenance can be preserved.

Potential categories include:

```text
regulatory guidance
peer-reviewed evidence
clinical guidelines
structured epidemiological data
additional biomedical ontologies
```

Additional sources should be evaluated based on evidence quality and interpretability rather than graph size alone.

## Browser Extension

The current browser extension primarily supports:

```text
prompt grounding
query evidence inspection
```

The backend already implements:

```text
POST /kg/verify-response
```

for post-generation claim verification, but that functionality is not yet fully surfaced in the ChatGPT UI.

### Future Work

A future extension could display claim-level verification directly next to generated text.

Possible features include:

```text
SUPPORTED badges
CONTRADICTED warnings
INSUFFICIENT_EVIDENCE labels
NOT_VERIFIABLE labels
expandable evidence
source links
provenance
confidence details
response grounding summary
```

This would make the backend verification system usable as an interactive fact-checking interface rather than only an API research prototype.

## Independent User Study

The original research direction considered user confidence and response credibility.

The completed project does **not** include a formal user study.

No claims are therefore made about improvements to:

```text
user trust
user satisfaction
decision quality
perceived credibility
clinical decision-making
```

### Future Work

A separate human-subject study could compare:

```text
ordinary LLM responses

LLM responses with source-backed KG grounding

LLM responses with claim-level verification labels
```

Possible outcomes could include:

```text
perceived reliability
ability to identify incorrect claims
trust calibration
source usage
decision confidence
```

Such a study should be designed independently from the current system-accuracy benchmark.

## Clinical Use

This project is not a clinical decision-support system.

It should not be used as a substitute for:

```text
medical advice
clinical guidelines
healthcare professionals
current public-health recommendations
```

The project evaluates a research architecture for factual grounding and verification.

## Summary

The strongest final result is not simply:

```text
79.0% case accuracy
```

The more informative finding is the difference between:

```text
94.4% evidence-route accuracy
```

and:

```text
82.4% verification-status accuracy
```

The system is usually able to identify the correct evidence domain.

The harder problem is determining whether the natural-language proposition actually agrees with that evidence.

The retrospective paired ablation reinforces this result:

```text
53.0% deterministic
       ->
79.0% semantic verification
```

while the remaining failures cluster around:

```text
negation
entity identity
state changes
quantifiers
scope
context
uncertainty
```

Future progress therefore depends less on simply retrieving more evidence and more on representing and comparing factual propositions precisely.

## Related Wiki Pages

- [System Architecture](System-Architecture)
- [Knowledge Graph Construction](Knowledge-Graph-Construction)
- [Verification Pipeline](Verification-Pipeline)
- [Evaluation and Results](Evaluation-and-Results)
- [Reproducibility](Reproducibility)
- [API Reference](API-Reference)
- [Browser Extension](Browser-Extension)