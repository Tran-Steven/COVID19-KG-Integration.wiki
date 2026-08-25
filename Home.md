# COVID19-KG-Integration

This Wiki contains the technical and research documentation for **Enhancing COVID-19 Information Verification in Large Language Models via Knowledge Graphs**.

The project investigates the use of a provenance-aware COVID-19 knowledge graph to ground and verify factual claims produced by Large Language Models.

The system integrates evidence from:

- World Health Organization
- ChEMBL
- Monarch Initiative

LLM responses are decomposed into factual claims, semantically interpreted, linked to knowledge-graph concepts, and evaluated against source-backed evidence.

## Verification Outcomes

Each claim is assigned one of four outcomes:

- `SUPPORTED`
- `CONTRADICTED`
- `INSUFFICIENT_EVIDENCE`
- `NOT_VERIFIABLE_WITH_CURRENT_KG`

## Final System

The merged COVID-19 knowledge graph contains:

- 742 nodes
- 934 edges

On the final frozen 100-case holdout evaluation, the system achieved:

- **79.0% case accuracy**
- **82.4% verification-status accuracy**
- **94.4% evidence-route accuracy**
- **94.7% claim-extraction F1**

A retrospective paired ablation on the same benchmark showed an increase from **53.0% to 79.0% case accuracy** after adding the integrated semantic-verification components.

## Wiki

Detailed documentation is organized into:

- [System Architecture](System-Architecture)
- [Knowledge Graph Construction](Knowledge-Graph-Construction)
- [Verification Pipeline](Verification-Pipeline)
- [Evaluation and Results](Evaluation-and-Results)
- [Reproducibility](Reproducibility)
- [API Reference](API-Reference)
- [Browser Extension](Browser-Extension)
- [Limitations and Future Work](Limitations-and-Future-Work)

## Project

Repository:

https://github.com/Tran-Steven/COVID19-KG-Integration

Research notes:

https://steven-tran.notion.site/Enhancing-COVID-19-Information-Verification-in-Large-Language-Models-via-Knowledge-Graphs-253089fcc6cf46009055aecd91f074bb

## Authors

Steven Tran  
Khoa Le  
Tushar Mishra  
Owen Na  
I. Budak Arpinar

**Neuro-Symbolic Computing Research Lab**  
School of Computing  
University of Georgia  
Athens, Georgia 30602-7404, USA