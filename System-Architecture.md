# System Architecture

COVID19-KG-Integration is an external grounding and verification system designed to work alongside a Large Language Model rather than modify or retrain the model itself.

The LLM remains responsible for generating natural-language responses. The knowledge-graph system provides structured evidence that can be used for prompt grounding and post-generation factual verification.

## High-Level Architecture

```text
                 +----------------------+
                 |     User Question    |
                 +----------+-----------+
                            |
                            v
                 +----------------------+
                 |   Browser Extension  |
                 +----------+-----------+
                            |
                            v
                 +----------------------+
                 |    FastAPI Backend   |
                 +----------+-----------+
                            |
            +---------------+---------------+
            |                               |
            v                               v
 +---------------------+         +---------------------+
 | Prompt Grounding    |         | Response           |
 |                     |         | Verification       |
 +----------+----------+         +----------+----------+
            |                               |
            |                               v
            |                    +---------------------+
            |                    | Factual Claim      |
            |                    | Extraction         |
            |                    +----------+----------+
            |                               |
            |                               v
            |                    +---------------------+
            |                    | Semantic           |
            |                    | Interpretation     |
            |                    +----------+----------+
            |                               |
            +---------------+---------------+
                            |
                            v
                 +----------------------+
                 | Entity / Concept     |
                 | Resolution           |
                 +----------+-----------+
                            |
                            v
                 +----------------------+
                 | Evidence Routing     |
                 +----------+-----------+
                            |
             +--------------+--------------+
             |              |              |
             v              v              v
      +------------+ +------------+ +-------------+
      | WHO        | | WHO        | | General     |
      | Evidence   | | History    | | KG          |
      +------------+ +------------+ +-------------+
             |              |              |
             +--------------+--------------+
                            |
                            v
                 +----------------------+
                 |       Neo4j          |
                 | Knowledge Graph      |
                 +----------+-----------+
                            |
                            v
                 +----------------------+
                 | Provenance-Aware     |
                 | Evidence             |
                 +----------+-----------+
                            |
                            v
                 +----------------------+
                 | Proposition          |
                 | Verification         |
                 +----------+-----------+
                            |
                            v
                 +----------------------+
                 | Confidence +         |
                 | Response Summary     |
                 +----------------------+
```

## Main Components

### Browser Extension

The browser extension connects the system to ChatGPT.

For user prompts, it can request relevant knowledge-graph context from the backend and augment the prompt with source-backed information.

The extension provides the user-facing integration layer, while the verification logic itself resides in the backend.

### FastAPI Backend

The backend coordinates the verification pipeline and exposes the project's API.

Major backend responsibilities include:

- factual claim extraction
- entity extraction and linking
- relation and semantic interpretation
- evidence-path routing
- knowledge-graph retrieval
- proposition verification
- evidence-grounding confidence
- response-level aggregation

The API communicates with Neo4j for graph retrieval.

## Factual Claim Extraction

An LLM response may contain several factual statements alongside conversational or non-factual text.

Instead of assigning one verification result to an entire response, the system first decomposes the response into individual factual claims.

For example:

```text
COVID-19 is caused by SARS-CoV-2, and vaccines reduce the risk of severe disease.
```

may be evaluated as separate propositions concerning:

```text
COVID-19 is caused by SARS-CoV-2.
Vaccines reduce the risk of severe disease.
```

Each extracted factual claim is then processed independently.

## Semantic Interpretation

Recognizing that a statement mentions COVID-19 is not enough to verify it.

The system must also determine what proposition the statement expresses.

For example, these sentences involve the same general topic but make different claims:

```text
A laboratory origin has been proven.

A laboratory origin cannot currently be ruled out.

There is no evidence that a laboratory origin is possible.
```

The final system therefore uses a rule-first semantic interpretation strategy.

Deterministic interpretation is attempted first for recognizable patterns.

When those rules cannot confidently resolve the intended meaning, the system can use embedding-based semantic fallbacks and constrained cross-encoder reranking.

The semantic models used by the final system are:

```text
BAAI/bge-small-en-v1.5
Xenova/ms-marco-MiniLM-L-6-v2
```

The semantic layer is used to improve interpretation rather than to generate factual evidence.

## Entity and Concept Resolution

Claims are connected to canonical knowledge-graph entities and concepts before evidence retrieval.

Examples include:

```text
COVID-19      -> MONDO:0100096
SARS-CoV-2    -> NCBITaxon:2697049
Long COVID    -> MONDO:0100320
```

Knowledge-graph terminology is combined with spaCy-based language processing to identify and link entities appearing in natural-language claims.

Specialized event and evidence nodes are excluded from ordinary entity matching when they would introduce noise.

## Evidence Routing

Not every factual question should be answered through the same type of graph lookup.

The system routes interpreted claims toward evidence paths appropriate to the proposition.

Three major routes are used:

```text
WHO structured evidence
WHO historical evidence
General biomedical knowledge graph
```

Specialized routes are preferred when the system recognizes a supported evidence domain.

Examples include:

```text
COVID-19 origin
vaccination
transmission
variants
Long COVID
current public-health risk
historical events
```

Claims that do not use one of these specialized routes can fall back to general graph retrieval.

## Knowledge Graph and Neo4j

The final merged knowledge graph combines evidence derived from:

- World Health Organization
- ChEMBL
- Monarch Initiative

The graph is stored in Neo4j.

The final merged build contains:

```text
742 nodes
934 edges
```

Graph assertions retain source and provenance information rather than being reduced to source-free facts.

The architecture allows multiple assertions involving similar entities and relationships to remain distinguishable when they originate from different evidence records.

## Provenance-Aware Retrieval

Retrieved evidence is normalized into a common representation before verification.

A normalized assertion contains information such as:

```text
subject
predicate
object
edge identifier
primary knowledge source
source dataset
references
source-specific metadata
```

WHO and historical evidence can additionally retain source text, dates, source URLs, semantic roles, and assessment information.

This allows the verifier to reason over a consistent evidence structure while still preserving where each assertion came from.

## Proposition Verification

Evidence retrieval and claim verification are intentionally separate steps.

Finding an edge related to a claim does not automatically mean that the claim is supported.

The verifier compares the proposition expressed by the claim with the meaning of the retrieved evidence.

Each claim receives one of four statuses:

```text
SUPPORTED
CONTRADICTED
INSUFFICIENT_EVIDENCE
NOT_VERIFIABLE_WITH_CURRENT_KG
```

This separation is important because missing evidence is not equivalent to contradictory evidence.

## Question Context

Some LLM responses depend on information stated in the user's question.

For example:

```text
User:
Does remdesivir treat COVID-19?

Response:
Yes, it is used as a treatment.
```

The response itself does not repeat the entity `remdesivir`.

The verifier can therefore retry an unresolved claim using the original question as additional context.

Use of question context remains observable in the verification result rather than being hidden.

## Evidence-Grounding Confidence

Verification results include a heuristic confidence score based on characteristics of the grounding process, including:

```text
evidence coverage
provenance completeness
relation certainty
entity-link certainty
evidence agreement
source diversity
recency
```

This score is explicitly uncalibrated.

It represents the strength of the evidence-grounding process and is not the probability that a claim is true.

## Response-Level Aggregation

After individual claims are verified, their results are combined into a response-level summary.

A single LLM response can therefore contain a mixture of:

```text
SUPPORTED
CONTRADICTED
INSUFFICIENT_EVIDENCE
NOT_VERIFIABLE_WITH_CURRENT_KG
```

The system also reports aggregate measures such as grounding score and knowledge-graph coverage.

This preserves claim-level detail instead of reducing an entire response to a single binary factuality label.

## Deployment Architecture

The runtime uses Docker Compose to coordinate two primary services:

```text
+-----------------------+
|      FastAPI API      |
|    localhost:8000     |
+-----------+-----------+
            |
            | Bolt
            v
+-----------------------+
|        Neo4j          |
|  7474 / 7687          |
+-----------------------+
```

The API container connects to Neo4j through the internal Docker network.

The merged knowledge-graph files are mounted into the API container for graph import.

Normal project startup is automated through:

```bash
./run.sh
```

## Design Principles

The system follows several design principles:

**Evidence is not ground truth by default.**  
The knowledge graph contains structured evidence from selected sources rather than an infallible truth oracle.

**Missing evidence does not imply falsity.**  
Unsupported propositions can remain insufficiently evidenced or outside the current graph's verification scope.

**Interpretation and retrieval are separate problems.**  
Finding relevant evidence does not guarantee that the evidence agrees with the proposition expressed by the claim.

**Provenance should remain visible.**  
Source information is preserved through graph construction and retrieval.

**Deterministic methods are preferred when sufficient.**  
Statistical semantic matching is used as a fallback rather than replacing interpretable rules throughout the pipeline.

**Scientific uncertainty should be preserved.**  
Evidence involving unresolved questions, such as SARS-CoV-2 origin, is represented using qualified assessments rather than forced binary conclusions.

## Related Wiki Pages

- [Knowledge Graph Construction](Knowledge-Graph-Construction)
- [Verification Pipeline](Verification-Pipeline)
- [Evaluation and Results](Evaluation-and-Results)
- [Reproducibility](Reproducibility)
- [API Reference](API-Reference)
- [Browser Extension](Browser-Extension)