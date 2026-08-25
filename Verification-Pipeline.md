# Verification Pipeline

The verification pipeline evaluates factual claims in Large Language Model responses against the project knowledge graph.

The system separates three problems that are often conflated:

1. understanding what proposition a sentence expresses
2. retrieving relevant evidence
3. deciding whether that evidence supports or conflicts with the proposition

This separation is central to the project.

## Pipeline Overview

```text
LLM Response
     |
     v
Factual Claim Extraction
     |
     v
Semantic Interpretation
     |
     v
Entity / Concept Resolution
     |
     v
Evidence Routing
     |
     v
Knowledge-Graph Retrieval
     |
     v
Proposition Verification
     |
     v
Confidence Scoring
     |
     v
Response-Level Aggregation
```

Each factual claim is evaluated independently.

## Factual Claim Extraction

LLM responses often contain multiple statements mixed with conversational language, uncertainty, or non-factual text.

The response verifier first identifies factual assertions that can be checked.

For example:

```text
COVID-19 is caused by SARS-CoV-2, and vaccines reduce the risk of severe disease.
```

can be decomposed into:

```text
COVID-19 is caused by SARS-CoV-2.
Vaccines reduce the risk of severe disease.
```

The `ResponseClaimExtractor` uses spaCy sentence segmentation together with deterministic filtering.

The extractor avoids treating every sentence as a factual claim.

Examples that may be filtered include:

```text
I'm not sure.
Sorry about that.
Would you like more information?
```

Questions are not treated as factual claims because the verifier evaluates assertions made in the response.

## Clause Splitting

Some sentences contain multiple independent propositions.

The system can split sentences at conjunctions or semicolons when each resulting segment forms a valid factual statement.

For example:

```text
COVID-19 is caused by SARS-CoV-2 and remdesivir is used to treat COVID-19.
```

may be divided into two claims.

Splitting is conservative.

If the resulting fragments would not form meaningful factual propositions on their own, the original sentence is retained.

Each extracted claim retains metadata such as:

```text
claim index
text
character offsets
extraction method
```

## Semantic Interpretation

After claim extraction, the system determines what the claim means.

This step is necessary because topic recognition alone is not sufficient for factual verification.

Consider:

```text
COVID-19 vaccines reduce severe disease.
```

and:

```text
COVID-19 vaccines completely prevent infection.
```

Both concern vaccination, but they express different propositions.

Likewise:

```text
A laboratory origin cannot be ruled out.
```

is not equivalent to:

```text
A laboratory origin has been proven.
```

The final system uses a rule-first semantic interpretation strategy.

## Deterministic Interpretation

Deterministic rules are attempted first.

Specialized resolvers recognize semantic patterns for domains including:

```text
biological cause
transmission
vaccination
Long COVID
current public-health risk
variants
origin
treatment
history
```

This approach provides predictable behavior for clearly recognizable claims.

It also reduces dependence on statistical similarity when a proposition can already be interpreted reliably.

## Semantic Fallback

Frozen holdout evaluation showed that lexical rules alone did not generalize well enough to varied natural-language phrasing.

The final system therefore adds semantic fallback behavior.

The main embedding model is:

```text
BAAI/bge-small-en-v1.5
```

through FastEmbed.

Prototype statements represent semantic classes such as:

```text
cause
treatment
history
origin
variants
out-of-scope
```

The input claim is embedded and compared with these prototypes.

## Similarity Thresholds

The main semantic matcher uses threshold and margin checks before accepting a class.

A high-confidence semantic match generally requires:

```text
similarity >= 0.70
```

with sufficient separation from the second-ranked class.

A lower-confidence fallback may be accepted around:

```text
similarity >= 0.62
```

when the margin from competing classes is larger.

The exact decision logic is intentionally conservative so that ambiguous claims can abstain instead of being forced into an incorrect route.

## Cross-Encoder Reranking

Ambiguous semantic candidates may be evaluated with:

```text
Xenova/ms-marco-MiniLM-L-6-v2
```

The cross-encoder is used as a constrained reranker.

It is not allowed to independently replace the embedding model's winning class.

A reranked result is accepted only when it agrees with the class already selected by the embedding stage.

The semantic interpretation cascade is therefore approximately:

```text
deterministic rule
      |
      v
high-confidence embedding match
      |
      v
lower-confidence separated fallback
      |
      v
constrained cross-encoder reranking
      |
      v
abstention
```

## Origin Proposition Semantics

SARS-CoV-2 origin claims require additional proposition-level interpretation.

The system distinguishes semantic classes such as:

```text
overall origin inconclusive
laboratory origin uncertain
laboratory origin ruled out
negative evidentiary support
positive evidentiary support
certainty about a specific hypothesis
certainty about the overall exact origin
```

This allows the verifier to distinguish statements like:

```text
A laboratory-related event remains possible but unproven.
```

from:

```text
A laboratory-related event has been ruled out.
```

or:

```text
A laboratory-related event has been proven.
```

Explicit lexical evidence is evaluated first, with semantic matching used as a fallback.

## Entity Extraction

The verifier identifies entities and concepts mentioned in each claim.

Entity extraction combines:

```text
knowledge-graph terminology
spaCy named-entity recognition
```

Knowledge-graph names and aliases are loaded into a case-insensitive spaCy `PhraseMatcher`.

Examples include:

```text
COVID-19
SARS-CoV-2
Long COVID
remdesivir
nirmatrelvir
```

When multiple spans overlap, longer or more specific graph matches are preferred.

## Entity Linking

Extracted entities are linked to candidates in Neo4j.

Candidate scoring favors:

```text
exact identifier match
exact name match
exact alias match
containment-based match
```

Specialized nodes such as event and information-content entities are excluded from ordinary general-purpose entity linking when they would introduce noise.

These entities remain available through specialized evidence routes.

## Evidence Routing

The verifier does not use one retrieval strategy for every claim.

Instead, it attempts specialized routes before generic graph lookup.

The main routing order is:

```text
Historical evidence
       |
       v
WHO structured evidence
       |
       v
General KG retrieval
```

## Historical Route

Historical claims are handled by a dedicated history retriever.

Examples include:

```text
When did WHO characterize COVID-19 as a pandemic?
```

or:

```text
Where was the initial WHO-linked outbreak report?
```

These claims are evaluated against event-oriented historical evidence rather than generic biomedical relationships.

Historical evidence is intentionally separated from biological origin claims.

## WHO Structured Route

Claims involving supported public-health domains can be routed to structured WHO evidence.

Examples include:

```text
origin
variants
vaccination
Long COVID
transmission
biological cause
current global public-health risk
```

The resolver maps natural-language claims onto structured semantic roles and, when possible, canonical subject and object identifiers.

For example, vaccine claims may target outcomes such as:

```text
severe disease
hospitalization
death
```

## General Graph Route

If no specialized WHO or historical route applies, the system can use the general graph retriever.

This path performs:

```text
entity linking
relation resolution
graph lookup
```

against the merged biomedical graph in Neo4j.

## Evidence Retrieval

Retrieved graph assertions are normalized before verification.

A normalized evidence item contains fields such as:

```text
subject
predicate
object
edge identifier
primary knowledge source
source dataset
references
source-specific attributes
```

WHO and historical evidence may additionally retain:

```text
source text
source date
source URL
semantic role
assessment information
event metadata
```

This allows verification logic to operate over a consistent evidence structure.

## Verification Statuses

The verifier assigns one of four primary outcomes.

### `SUPPORTED`

The available knowledge-graph evidence directly supports the proposition expressed by the claim.

Example:

```text
Claim:
COVID-19 is caused by SARS-CoV-2.

Result:
SUPPORTED
```

when the retrieved evidence supports that causal relationship.

### `CONTRADICTED`

The available evidence conflicts with the proposition expressed by the claim.

This outcome requires contradictory evidence.

It is not used simply because supporting evidence is absent.

### `INSUFFICIENT_EVIDENCE`

The claim maps to a modeled evidence domain, but the available evidence is not sufficient to support or contradict the specific proposition.

For example, the graph may contain evidence about vaccine protection against severe disease but not enough evidence to resolve a stronger or differently scoped claim.

### `NOT_VERIFIABLE_WITH_CURRENT_KG`

The claim cannot be evaluated using the concepts and relations represented in the current graph.

This can occur when:

```text
the claim is outside the modeled domain
the required relation is not represented
the relevant concept is not modeled
the proposition cannot be resolved reliably
```

## Why Missing Evidence Is Not Contradiction

A central rule of the verifier is:

```text
no supporting evidence
    !=
claim is false
```

The knowledge graph is intentionally incomplete.

As a result, lack of a supporting edge cannot automatically produce `CONTRADICTED`.

This distinction prevents the graph from being treated as an infallible truth oracle.

## Proposition-Aware Verification

Verification is not performed using relation existence alone.

The verifier examines the proposition expressed by the claim.

This is especially important for domains such as:

```text
cause
vaccination
transmission
treatment
origin
```

For example:

```text
Remdesivir has been studied for COVID-19.
```

is not equivalent to:

```text
Remdesivir definitely cures COVID-19.
```

Similarly:

```text
Vaccines reduce the risk of severe disease.
```

is not equivalent to:

```text
Vaccines completely prevent infection.
```

The verifier therefore considers the semantics of the claim in addition to the retrieved graph relation.

## Treatment Semantics

Treatment verification distinguishes among relationships such as:

```text
biolink:treats
biolink:in_clinical_trials_for
biolink:studied_to_treat
```

A clinical-trial association is not automatically interpreted as established treatment efficacy.

This prevents overly strong claims from being supported by weaker study evidence.

## Vaccination Semantics

WHO vaccine evidence is modeled around specific outcomes such as:

```text
severe disease
hospitalization
death
```

A claim about one of those modeled outcomes can be evaluated directly.

A stronger claim such as:

```text
COVID-19 vaccines completely prevent infection.
```

is not automatically contradicted simply because the current graph does not encode that proposition.

Depending on the available evidence and interpretation, it may instead receive:

```text
INSUFFICIENT_EVIDENCE
```

## Transmission Semantics

Transmission verification considers:

```text
transmission mechanism
context
negation
qualifiers
scope
```

For example, a positive statement about respiratory transmission should not automatically support a negated version of the same proposition.

## Origin Semantics

Origin verification preserves the qualification of WHO SAGO evidence.

Examples include distinctions between:

```text
best supported
possible but unproven
not ruled out
unsupported
inconclusive
proven
ruled out
```

This prevents a nuanced scientific assessment from being flattened into a simple binary origin judgment.

## Question Context

LLM responses frequently omit entities that are explicit in the user's preceding question.

Example:

```text
User:
Does remdesivir treat COVID-19?

Response:
Yes, it is used as a treatment.
```

The response claim does not explicitly repeat `remdesivir`.

The system therefore supports contextual retry.

The process is approximately:

```text
verify claim directly
       |
       v
if unresolved or insufficient
       |
       v
retry using original question as context
       |
       v
use contextual result only if stronger
```

Question context is only applied when appropriate.

The system avoids overriding a claim that already contains explicit context.

Each claim result exposes whether question context was used.

## Evidence-Grounding Confidence

Each verification result includes a heuristic confidence score.

The score combines seven components:

| Component | Weight |
| --- | ---: |
| Evidence coverage | 0.20 |
| Provenance completeness | 0.15 |
| Relation certainty | 0.15 |
| Entity-link certainty | 0.15 |
| Evidence agreement | 0.15 |
| Source diversity | 0.15 |
| Recency | 0.05 |

The final score is bounded below 1.0.

Special caps are applied to some outcomes.

For example:

```text
NOT_VERIFIABLE_WITH_CURRENT_KG
max confidence: 0.45
```

and an `INSUFFICIENT_EVIDENCE` result with no retrieved evidence is capped lower than fully supported results.

## Confidence Labels

The system uses approximate labels:

```text
High
>= 0.85

Medium
>= 0.65

Low
< 0.65
```

The confidence score is explicitly marked:

```text
calibrated: false
```

It should not be interpreted as:

```text
probability that the claim is true
```

or:

```text
probability that the verification decision is correct
```

It instead summarizes characteristics of the evidence-grounding process.

## Response-Level Aggregation

After every factual claim is verified, the system aggregates claim-level results.

A response can therefore contain a mixture such as:

```text
2 SUPPORTED
1 CONTRADICTED
1 INSUFFICIENT_EVIDENCE
1 NOT_VERIFIABLE_WITH_CURRENT_KG
```

The system does not force the complete response into a single binary factuality label.

## Grounding Score

The response grounding score is:

```text
number of SUPPORTED factual claims
----------------------------------
total extracted factual claims
```

This measures how much of the response is positively grounded by the current knowledge graph.

It is not a probability that the response is correct.

## Coverage Ratio

The knowledge-graph coverage ratio is:

```text
SUPPORTED
+ CONTRADICTED
+ INSUFFICIENT_EVIDENCE
----------------------------------
total extracted factual claims
```

This measures how much of the response falls within evidence domains represented by the current graph.

## Aggregate Status

The response verifier can also produce an aggregate summary.

Examples include:

```text
SUPPORTED
CONTRADICTED
INSUFFICIENT_EVIDENCE
NOT_VERIFIABLE_WITH_CURRENT_KG
MIXED
NO_FACTUAL_CLAIMS
```

`MIXED` is used when the claims do not all share the same outcome.

`NO_FACTUAL_CLAIMS` is returned when no factual assertions are extracted from the response.

## API Endpoint

Response-level verification is exposed through:

```text
POST /kg/verify-response
```

The request contains the response text and can also include the original user question.

The endpoint returns:

```text
extracted claims
claim-level verification results
evidence
confidence
question-context usage
aggregate response summary
grounding score
coverage ratio
```

## Design Principles

The verification pipeline follows several principles.

**Interpretation comes before verification.**  
The system must understand the proposition before comparing it with evidence.

**Evidence retrieval and entailment are different tasks.**  
Relevant evidence does not automatically support the claim.

**Missing evidence is not contradiction.**  
The graph is incomplete by design.

**Uncertainty should be preserved.**  
Scientific evidence can remain inconclusive rather than being forced into a binary outcome.

**Deterministic logic is preferred when sufficient.**  
Embedding-based methods are used as fallbacks.

**Verification is claim-level.**  
Complex LLM responses can contain both supported and unsupported statements.

**Confidence reflects grounding, not truth probability.**  
The score summarizes evidence characteristics and is not calibrated as factual correctness.

## Related Wiki Pages

- [System Architecture](System-Architecture)
- [Knowledge Graph Construction](Knowledge-Graph-Construction)
- [Evaluation and Results](Evaluation-and-Results)
- [Reproducibility](Reproducibility)
- [API Reference](API-Reference)