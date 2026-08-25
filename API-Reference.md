# API Reference

COVID19-KG-Integration exposes a FastAPI backend for natural-language analysis, knowledge-graph retrieval, prompt grounding, and factual response verification.

## Base URL

After starting the project with:

```bash
./run.sh
```

the API is available at:

```text
http://localhost:8000
```

Interactive FastAPI documentation:

```text
http://localhost:8000/docs
```

## Request Types

Most endpoints accept one of three request shapes.

### Text Request

```json
{
  "text": "Does remdesivir treat COVID-19?"
}
```

### Response Verification Request

```json
{
  "question": "Does remdesivir treat COVID-19?",
  "response": "Remdesivir is used to treat COVID-19."
}
```

### Entity Request

```json
{
  "entity": "COVID-19"
}
```

---

# Health

## `GET /health`

Checks whether the API is running.

```bash
curl -s http://localhost:8000/health
```

Response:

```json
{
  "status": "ok"
}
```

---

# Response Verification

## `POST /kg/verify-response`

This is the primary endpoint for post-generation factual verification.

It:

1. extracts factual claims from an LLM response
2. verifies each claim independently
3. retries unresolved claims with the original question as context when appropriate
4. aggregates the claim-level results into a response summary

### Request

```json
{
  "question": "Does remdesivir treat COVID-19?",
  "response": "Remdesivir is used to treat COVID-19."
}
```

### cURL

```bash
curl -s \
  -X POST \
  http://localhost:8000/kg/verify-response \
  -H "Content-Type: application/json" \
  -d '{
    "question": "Does remdesivir treat COVID-19?",
    "response": "Remdesivir is used to treat COVID-19."
  }'
```

### Response Structure

```json
{
  "question": "...",
  "response": "...",
  "claimCount": 1,
  "summary": {
    "status": "...",
    "claimCount": 1,
    "supportedCount": 0,
    "contradictedCount": 0,
    "insufficientEvidenceCount": 0,
    "notVerifiableCount": 0,
    "verifiableClaimCount": 0,
    "needsAttentionCount": 0,
    "supportedRatio": null,
    "coverageRatio": null,
    "groundingScore": null,
    "method": "...",
    "explanation": "..."
  },
  "claims": [
    {
      "index": 0,
      "text": "...",
      "start": 0,
      "end": 0,
      "extractionMethod": "...",
      "usedQuestionContext": false,
      "retrieval": {}
    }
  ]
}
```

Each claim contains its own retrieval and verification result.

Possible verification statuses include:

```text
SUPPORTED
CONTRADICTED
INSUFFICIENT_EVIDENCE
NOT_VERIFIABLE_WITH_CURRENT_KG
```

A response summary may also report aggregate states such as:

```text
MIXED
NO_FACTUAL_CLAIMS
```

---

# Knowledge-Graph Retrieval

## `POST /kg/retrieve`

Runs the verification retrieval pipeline for a single natural-language statement or question.

The backend automatically selects between:

```text
history
WHO structured evidence
general relationship retrieval
```

### Request

```json
{
  "text": "COVID-19 is caused by SARS-CoV-2."
}
```

### cURL

```bash
curl -s \
  -X POST \
  http://localhost:8000/kg/retrieve \
  -H "Content-Type: application/json" \
  -d '{
    "text": "COVID-19 is caused by SARS-CoV-2."
  }'
```

### Major Response Fields

```text
text
verificationType
verification
entities
relation
relationships
facts
history
```

`verificationType` identifies the selected evidence route.

Typical values are:

```text
relationship
who
history
```

---

# Verification Result

Retrieval responses include a verification object.

General structure:

```json
{
  "status": "SUPPORTED",
  "reason": "...",
  "evidenceCount": 1,
  "method": "...",
  "confidence": {
    "score": 0.0,
    "level": "...",
    "target": "...",
    "calibrated": false,
    "components": {},
    "weights": {},
    "explanation": "..."
  }
}
```

The confidence value is an evidence-grounding heuristic.

It is explicitly:

```text
calibrated: false
```

and should not be interpreted as the probability that the claim is true.

---

# Evidence Representation

Graph facts returned through the API use a normalized structure.

```json
{
  "subject": {
    "id": "...",
    "name": "...",
    "categories": []
  },
  "predicate": "...",
  "object": {
    "id": "...",
    "name": "...",
    "categories": []
  },
  "evidence": {
    "edgeId": "...",
    "primaryKnowledgeSource": "...",
    "providedBy": [],
    "sourceDataset": "...",
    "references": [],
    "maxPhaseForIndication": null,
    "attributes": {}
  }
}
```

This allows evidence from WHO, ChEMBL, and Monarch to be processed through a common API representation while retaining source metadata.

---

# Grounding Context

## `POST /kg/context`

Builds a text grounding context from the evidence retrieved for a query.

### Request

```json
{
  "text": "How does COVID-19 spread?"
}
```

### cURL

```bash
curl -s \
  -X POST \
  http://localhost:8000/kg/context \
  -H "Content-Type: application/json" \
  -d '{
    "text": "How does COVID-19 spread?"
  }'
```

The response includes the normal retrieval fields plus:

```text
context
```

The context contains evidence and verification information formatted for downstream grounding.

---

# Prompt Augmentation

## `POST /kg/augment`

Builds an augmented prompt containing knowledge-graph grounding context.

This endpoint is used for pre-generation grounding.

### Request

```json
{
  "text": "How does COVID-19 spread?"
}
```

### cURL

```bash
curl -s \
  -X POST \
  http://localhost:8000/kg/augment \
  -H "Content-Type: application/json" \
  -d '{
    "text": "How does COVID-19 spread?"
  }'
```

The response includes the normal grounding fields plus:

```text
hasEvidence
augmentedPrompt
```

`hasEvidence` indicates whether relevant graph or historical evidence was retrieved.

`augmentedPrompt` contains the prompt produced for the external language-model interface.

---

# Historical Evidence

## `POST /kg/history`

Directly queries the dedicated WHO historical evidence retriever.

### Request

```json
{
  "text": "When did WHO characterize COVID-19 as a pandemic?"
}
```

### cURL

```bash
curl -s \
  -X POST \
  http://localhost:8000/kg/history \
  -H "Content-Type: application/json" \
  -d '{
    "text": "When did WHO characterize COVID-19 as a pandemic?"
  }'
```

Historical responses can include:

```text
interpretation
answer
evidence
```

Historical evidence may retain:

```text
event identifier
event name
event type
date
source text
source URL
semantic role
related entity
```

---

# Entity Context

## `POST /kg/entity`

Retrieves graph context associated with an entity string.

### Request

```json
{
  "entity": "COVID-19"
}
```

### cURL

```bash
curl -s \
  -X POST \
  http://localhost:8000/kg/entity \
  -H "Content-Type: application/json" \
  -d '{
    "entity": "COVID-19"
  }'
```

Response:

```json
{
  "entity": "COVID-19",
  "context": []
}
```

The contents of `context` depend on the matching graph entity and relationships stored in Neo4j.

---

# NLP Endpoints

The backend also exposes lower-level endpoints used for development and inspection.

## `POST /nlp/entities`

Extracts entities from text.

```bash
curl -s \
  -X POST \
  http://localhost:8000/nlp/entities \
  -H "Content-Type: application/json" \
  -d '{
    "text": "Remdesivir is used for COVID-19."
  }'
```

An extracted entity contains:

```text
text
type
start
end
```

---

## `POST /nlp/link`

Extracts entities and links them to knowledge-graph candidates.

Linked candidates contain:

```text
id
name
categories
aliases
score
```

Example:

```bash
curl -s \
  -X POST \
  http://localhost:8000/nlp/link \
  -H "Content-Type: application/json" \
  -d '{
    "text": "Remdesivir is used for COVID-19."
  }'
```

---

## `POST /nlp/relation`

Extracts the primary linguistic relation from text.

The relation object contains:

```text
text
normalized
root
```

Example:

```bash
curl -s \
  -X POST \
  http://localhost:8000/nlp/relation \
  -H "Content-Type: application/json" \
  -d '{
    "text": "COVID-19 is caused by SARS-CoV-2."
  }'
```

---

## `POST /nlp/analyze`

Combines:

```text
entity extraction
entity linking
relation extraction
```

into one request.

```bash
curl -s \
  -X POST \
  http://localhost:8000/nlp/analyze \
  -H "Content-Type: application/json" \
  -d '{
    "text": "COVID-19 is caused by SARS-CoV-2."
  }'
```

---

## `POST /nlp/interpret`

Runs the higher-level interpretation pipeline.

The response includes:

```text
relation
ambiguity information
resolved outcomes
relation intent
semantic direction
interpretation method
```

Example:

```bash
curl -s \
  -X POST \
  http://localhost:8000/nlp/interpret \
  -H "Content-Type: application/json" \
  -d '{
    "text": "Vaccination reduces the risk of severe COVID-19."
  }'
```

---

## `POST /nlp/semantic`

Provides lower-level semantic candidate rankings.

It returns candidate rankings for:

```text
intent
outcome
direction
```

This endpoint is primarily useful for development and debugging of semantic interpretation.

---

# Endpoint Summary

| Method | Endpoint | Purpose |
| --- | --- | --- |
| GET | `/health` | API health check |
| POST | `/kg/verify-response` | Verify factual claims in an LLM response |
| POST | `/kg/retrieve` | Retrieve evidence and verify one statement |
| POST | `/kg/context` | Build grounding context |
| POST | `/kg/augment` | Produce an evidence-augmented prompt |
| POST | `/kg/history` | Query historical WHO evidence |
| POST | `/kg/entity` | Inspect graph context for an entity |
| POST | `/nlp/entities` | Extract entities |
| POST | `/nlp/link` | Link entities to graph candidates |
| POST | `/nlp/relation` | Extract a linguistic relation |
| POST | `/nlp/analyze` | Run combined NLP analysis |
| POST | `/nlp/interpret` | Inspect interpreted semantics |
| POST | `/nlp/semantic` | Inspect semantic candidate rankings |

## Interactive Documentation

FastAPI automatically exposes an interactive OpenAPI interface.

With the project running, open:

```text
http://localhost:8000/docs
```

This is the easiest way to inspect the current request and response schemas and execute individual endpoints manually.

## Related Wiki Pages

- [System Architecture](System-Architecture)
- [Knowledge Graph Construction](Knowledge-Graph-Construction)
- [Verification Pipeline](Verification-Pipeline)
- [Evaluation and Results](Evaluation-and-Results)
- [Reproducibility](Reproducibility)
- [Browser Extension](Browser-Extension)