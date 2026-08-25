# Knowledge Graph Construction

The final COVID-19 knowledge graph combines biomedical and public-health evidence from three primary sources:

- World Health Organization (WHO)
- ChEMBL
- Monarch Initiative

These sources serve different roles within the verification system.

Rather than maximizing graph size, the project prioritizes relationships that are interpretable, relevant to common COVID-19 claims, and accompanied by usable provenance.

## Overview

```text
Monarch Knowledge Graph
        |
        v
COVID-19 Subgraph
        |
        +-------------------+
                            |
ChEMBL COVID-19 Data        |
        |                   |
        v                   |
Drug / Indication Graph     |
        |                   |
        +-------------------+
                            |
WHO Public-Health Sources   |
        |                   |
        v                   |
WHO Evidence Graph          |
        |                   |
        +-------------------+
                            |
                            v
                  +-------------------+
                  |   Merge Process   |
                  +---------+---------+
                            |
                            v
                  +-------------------+
                  | COVID-19 KG       |
                  | 742 nodes         |
                  | 934 edges         |
                  +---------+---------+
                            |
                            v
                         Neo4j
```

## Source Selection

The three final sources were selected because they provide complementary types of evidence.

### Monarch Initiative

The Monarch Initiative provides standardized biomedical entities and relationships.

It is useful for concepts such as:

- diseases
- pathogens
- phenotypes
- biological models
- subclass relationships
- biomedical associations

Monarch provides broad biomedical structure, but its local COVID-19 neighborhood does not contain enough detailed public-health or treatment evidence for the full verification task.

### ChEMBL

ChEMBL provides structured drug and indication data.

It was added to improve coverage for claims involving:

- COVID-19 treatments
- clinical trials
- drugs studied for COVID-19

ChEMBL is particularly useful because treatment-related relationships can be represented differently depending on the recorded clinical phase instead of treating every drug association as confirmed treatment evidence.

### World Health Organization

WHO evidence was added to cover factual areas that are poorly represented by biomedical graph relationships alone.

These include:

- COVID-19 transmission
- vaccination
- severe disease outcomes
- Long COVID
- SARS-CoV-2 variants
- current global public-health risk
- COVID-19 history
- SARS-CoV-2 origin assessments

WHO material also provides human-readable source documents that can be retained as evidence provenance.

## Monarch Knowledge Graph

The full Monarch Knowledge Graph is downloaded from the Monarch Initiative data distribution.

Because the complete graph is very large, the project does not import the entire dataset into the final COVID-19 graph.

Instead, the system extracts a small COVID-centered subgraph.

### Seed Entities

The extraction begins with two canonical identifiers:

```text
MONDO:0100096
COVID-19
```

and:

```text
NCBITaxon:2697049
SARS-CoV-2
```

These identifiers act as seed nodes.

The extraction script scans the Monarch graph and selects neighboring entities and relationships connected to those seeds.

### Final Monarch Slice

The final one-hop project slice contains:

```text
16 nodes
22 edges
```

Relationship counts include:

```text
15  model_of
3   has_phenotype
2   subclass_of
2   related_to
```

This graph contributes useful biomedical context but does not provide sufficient treatment coverage on its own.

## ChEMBL COVID-19 Graph

COVID-19 drug-indication records are retrieved from the ChEMBL API using:

```text
MONDO:0100096
```

as the disease identifier.

For each indication record, the project retrieves the associated molecule and creates a chemical entity node.

Drug-indication relationships are then mapped according to the indication's maximum reported clinical phase.

## Clinical Phase Mapping

The implemented mapping is:

```text
Phase 4
    |
    v
biolink:treats
```

```text
Phase 1-3
    |
    v
biolink:in_clinical_trials_for
```

```text
Unknown / unusable phase
    |
    v
biolink:studied_to_treat
```

This distinction is important.

A drug appearing in a clinical study is not automatically treated as established evidence that the drug successfully treats COVID-19.

The mapping represents how the project interprets the ChEMBL indication metadata and should not be interpreted as proof of clinical efficacy based solely on trial phase.

### Example Molecules

Examples represented in the ChEMBL graph include:

```text
CHEMBL163
Ritonavir
```

```text
CHEMBL2105759
Baricitinib
```

```text
CHEMBL4065616
Remdesivir
```

```text
CHEMBL4802135
Nirmatrelvir
```

### Final ChEMBL Slice

The generated graph contains:

```text
552 nodes
590 edges
```

Relationship counts include:

```text
570  biolink:in_clinical_trials_for
17   biolink:treats
3    biolink:studied_to_treat
```

## WHO Evidence Graph

WHO evidence is constructed from a curated collection of source documents rather than from one existing graph.

The final build includes contemporary WHO material covering several major COVID-19 topics.

## WHO Sources

The project uses WHO sources including:

- Coronavirus disease (COVID-19) fact sheet
- Post COVID-19 condition / Long COVID fact sheet
- Tracking SARS-CoV-2 variants
- COVID-19 vaccination policy material
- WHO position paper on COVID-19 vaccines
- WHO global COVID-19 risk assessment
- SAGO assessment of the origins of SARS-CoV-2
- WHO COVID-19 historical timeline

Each source is acquired directly and processed into structured evidence.

## Source Acquisition

Raw source material is retained during graph construction.

Depending on the WHO source, this can include:

```text
HTML
PDF
```

Source metadata may include:

```text
source name
source URL
source date
retrieval timestamp
HTTP status
content type
downloaded file
SHA-256 digest
```

Expected-content checks are also performed during acquisition.

If a downloaded WHO page no longer contains the expected material, the builder can fail rather than silently constructing a graph from an incomplete or changed page.

## Deterministic Evidence Extraction

The WHO graph is not constructed by asking an LLM to invent graph relationships from arbitrary source text.

Instead, the project uses deterministic source-specific extraction and normalization.

Assertions are assigned explicit semantic roles representing the meaning needed by the verifier.

Examples include:

```text
causes
transmitted_via
transmission_risk_context
protects_against
variant_under_monitoring
global_public_health_risk_level
origin_hypothesis_assessment
overall_origin_status
```

This produces a smaller but more interpretable graph.

## WHO Vaccination Evidence

Vaccination evidence is modeled around specific outcomes.

For example, WHO evidence can represent protection against:

```text
severe disease
hospitalization
death
```

The project does not convert these assertions into an unrestricted claim that vaccination completely prevents SARS-CoV-2 infection.

This distinction allows the verifier to separate supported vaccine outcomes from stronger claims that are not represented by the evidence.

## SARS-CoV-2 Origin Evidence

Origin evidence requires more careful representation than a simple binary relationship.

The graph therefore represents separate origin hypotheses and their evidence status.

### Natural Zoonotic Spillover

Natural zoonotic spillover is represented as the hypothesis best supported by the available scientific evidence.

### Accidental Laboratory-Related Event

An accidental laboratory-related event is represented as:

```text
not proven
not ruled out
```

based on the available information.

### Cold-Chain Introduction

The cold-chain introduction hypothesis is represented as lacking additional supporting evidence.

### Deliberate Laboratory Manipulation

Deliberate laboratory manipulation is represented as lacking scientific evidence supporting it over natural processes.

### Overall Origin

The overall exact origin of SARS-CoV-2 is represented separately as:

```text
inconclusive
```

pending additional scientific information or data.

This representation preserves the epistemic status of the WHO assessment rather than collapsing uncertainty into a binary true/false origin label.

## WHO Historical Evidence

Historical COVID-19 evidence is derived from the WHO COVID-19 timeline.

The timeline is downloaded and transformed into dated event records.

Each event can retain information such as:

```text
event identifier
event date
source text
source URL
related entities
semantic role
```

Examples represented by the historical graph include:

```text
31 December 2019
WHO China Country Office learned of the Wuhan pneumonia report
```

and:

```text
11 March 2020
WHO characterized COVID-19 as a pandemic
```

Historical events are modeled separately from questions about the biological origin of SARS-CoV-2.

For example:

```text
Where was the first WHO-reported outbreak?
```

is not treated as equivalent to:

```text
Where did SARS-CoV-2 biologically originate?
```

## Final WHO Graph

The WHO portion of the final system contains:

```text
178 nodes
322 edges
145 evidence statements
```

## KG-COVID-19 Source Audit

A larger pre-existing COVID-19 knowledge graph, KG-COVID-19, was also evaluated during development.

The audited snapshot contained:

```text
574,778 nodes
24,145,562 edges
```

Despite being substantially larger than the final project graph, size alone did not make it better suited to the verification task.

The audit found that relevant neighborhoods were frequently dominated by broad relationships such as:

```text
biolink:mentions
```

and generic molecular interactions.

The snapshot also provided weaker support for some newer or highly specific concepts needed by the verifier.

Examples included limited usefulness for newer treatment concepts such as nirmatrelvir / Paxlovid.

As a result, KG-COVID-19 was evaluated but not selected as a primary source for the final merged verification graph.

The project instead favors smaller source subsets with:

- interpretable predicates
- direct relevance to verification tasks
- explicit provenance
- controllable semantic meaning

## Graph Integration

The source graphs are merged using:

```text
scripts/merge_covid_kg.py
```

The merge process combines:

```text
Monarch COVID-19 subgraph
ChEMBL COVID-19 graph
WHO COVID-19 evidence graph
```

Shared canonical entities are deduplicated.

For example, COVID-19 may appear in multiple source graphs but is represented using the same canonical identifier.

## Final Merged Graph

The final merged graph contains:

```text
742 nodes
934 edges
```

The final node count is smaller than the sum of the individual source node counts because some canonical entities are shared across datasets.

## Node Representation

Nodes contain fields such as:

```text
id
name
category
synonyms
cross-references
source information
```

Canonical identifiers are retained whenever possible.

Examples include:

```text
MONDO
NCBITaxon
ChEMBL
```

The WHO graph also introduces local project identifiers for concepts that do not have an appropriate external identifier for the specific evidence representation.

## Edge Representation

Relationships preserve more than only:

```text
subject
predicate
object
```

An edge can additionally include:

```text
edge identifier
primary knowledge source
provider
source dataset
references
semantic role
clinical phase
source-specific attributes
```

Distinct source assertions are preserved rather than automatically collapsing every identical subject-predicate-object combination into a single source-free fact.

## Evidence Normalization

Different source graphs use different schemas.

Before verification, retrieved assertions are therefore normalized into a common structure.

A normalized fact follows the general form:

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
    "providedBy": "...",
    "sourceDataset": "...",
    "references": [],
    "maxPhaseForIndication": null,
    "attributes": {}
  }
}
```

WHO evidence may additionally contain:

```text
source text
source URL
source date
source identifier
assessment information
semantic role
```

Historical evidence can retain:

```text
event identifier
event date
event text
source URL
```

## Provenance

Provenance is a central part of the project.

The graph is not intended to return anonymous facts.

Where available, evidence retains information about:

```text
which dataset supplied the assertion
which source document supported it
which graph edge represents it
which references were attached
when the source was published or retrieved
```

This allows verification output to remain connected to its underlying evidence.

## Rebuilding the Graph

For normal use, the entire process is automated:

```bash
./run.sh
```

To force a new data build:

```bash
./run.sh --refresh-data
```

The individual scripts remain available for research reproducibility.

### Monarch

```bash
python3 scripts/download_kg.py
python3 scripts/extract_covid_subgraph.py
```

### ChEMBL

```bash
python3 scripts/download_chembl_covid.py
```

### WHO Timeline

```bash
python3 scripts/download_who_covid_timeline.py
python3 scripts/transform_who_covid_timeline.py
python3 scripts/build_who_covid_history.py
```

### WHO Evidence

```bash
python3 scripts/build_who_covid_kg.py
```

### Merge

```bash
python3 scripts/merge_covid_kg.py
```

## Design Rationale

The graph-construction strategy follows several principles.

**Relevance over raw size.**  
A smaller graph containing interpretable evidence can be more useful for verification than a much larger graph dominated by generic relationships.

**Clinical-study evidence is not automatically treatment evidence.**  
ChEMBL relationships preserve distinctions between clinical trials, studied indications, and modeled treatment relationships.

**Scientific uncertainty should remain explicit.**  
Origin evidence is represented using hypothesis-specific assessments rather than forced binary conclusions.

**Provenance should survive graph integration.**  
Merging datasets should not remove information about where an assertion originated.

**Missing graph evidence should not imply falsity.**  
The graph is intentionally incomplete and is not treated as an oracle.

## Related Wiki Pages

- [System Architecture](System-Architecture)
- [Verification Pipeline](Verification-Pipeline)
- [Evaluation and Results](Evaluation-and-Results)
- [Reproducibility](Reproducibility)