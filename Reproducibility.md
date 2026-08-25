# Reproducibility

This page documents how to build and run COVID19-KG-Integration from a fresh clone and how to reproduce the project's evaluation results.

The project provides a one-command setup for normal use while retaining the individual construction and evaluation scripts for research reproducibility.

## Quick Start

### Requirements

- Docker Desktop
- Docker Compose
- Python 3.10+
- Internet access during the initial data build
- Git

Clone the repository:

```bash
git clone https://github.com/Tran-Steven/COVID19-KG-Integration.git
cd COVID19-KG-Integration
```

Run:

```bash
./run.sh
```

The launcher automatically prepares the knowledge graph, starts Neo4j, imports the graph, builds the FastAPI backend, and waits until the API is healthy.

A successful startup ends with output similar to:

```text
COVID-19 KG Integration is running.

API:        http://localhost:8000
API docs:   http://localhost:8000/docs
Neo4j:      http://localhost:7474
```

Verify the backend:

```bash
curl -s http://localhost:8000/health
```

Expected response:

```json
{"status":"ok"}
```

## What `run.sh` Does

On a fresh clone, the launcher performs the following pipeline:

```text
Check Docker / Python
        |
        v
Create local virtual environment
        |
        v
Install data-build dependencies
        |
        v
Download Monarch KG
        |
        v
Extract Monarch COVID-19 subgraph
        |
        v
Build ChEMBL COVID-19 graph
        |
        v
Download WHO timeline
        |
        v
Transform WHO timeline
        |
        v
Build WHO historical graph
        |
        v
Build WHO evidence graph
        |
        v
Merge graph sources
        |
        v
Start Neo4j
        |
        v
Import merged graph
        |
        v
Build + Start FastAPI
        |
        v
Health Check
```

Generated graph data is reused on later runs, so subsequent startup is considerably faster.

## Stop the System

```bash
./run.sh --stop
```

## Force a Complete Data Rebuild

To discard locally generated graph data and rebuild from the external sources:

```bash
./run.sh --refresh-data
```

This should be used when intentionally testing the graph-construction pipeline against the current upstream sources.

Because external source pages and datasets may change over time, a newly rebuilt graph may not be byte-for-byte identical to the graph used for the preserved evaluation.

## Initial Build Size

The first build can take substantially longer than later runs.

The main reason is the Monarch Knowledge Graph.

The project downloads the full Monarch graph before extracting the much smaller COVID-19 neighborhood used by the final system.

The final Monarch slice itself contains only:

```text
16 nodes
22 edges
```

but the source graph used to construct it is much larger.

## Generated Data

Generated graph data is stored under:

```text
resources/
```

Major directories include:

```text
resources/monarch-kg/
resources/monarch-covid/
resources/chembl-covid/
resources/who-covid-timeline/
resources/who-covid-history/
resources/who-covid-kg/
resources/covid-kg/
```

Most generated files are intentionally excluded from Git.

The repository contains the code required to recreate them.

## Final Graph

The final merged graph used by the verification system contains:

```text
742 nodes
934 edges
```

A successful import should report:

```text
Imported 742 nodes and 934 edges.
```

when reproducing the project graph used during the final evaluation.

If upstream data is refreshed, these counts may change.

## Manual Data Construction

Normal use should rely on:

```bash
./run.sh
```

The individual commands below are provided for reproducibility and debugging.

## 1. Install Data Dependencies

Create a local environment:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

Install data-processing dependencies:

```bash
python3 -m pip install -r requirements-data.txt
```

## 2. Download Monarch

```bash
python3 scripts/download_kg.py
```

Output:

```text
resources/monarch-kg/
```

The script records source metadata and SHA-256 information alongside the downloaded graph.

## 3. Extract the Monarch COVID-19 Subgraph

```bash
python3 scripts/extract_covid_subgraph.py
```

The extraction uses the canonical seed entities:

```text
MONDO:0100096
COVID-19
```

and:

```text
NCBITaxon:2697049
SARS-CoV-2
```

Output:

```text
resources/monarch-covid/
```

## 4. Build the ChEMBL COVID-19 Graph

```bash
python3 scripts/download_chembl_covid.py
```

Output:

```text
resources/chembl-covid/
```

The generated ChEMBL graph used by the final system contains:

```text
552 nodes
590 edges
```

## 5. Download the WHO COVID-19 Timeline

```bash
python3 scripts/download_who_covid_timeline.py
```

Output includes:

```text
resources/who-covid-timeline/timeline.html
resources/who-covid-timeline/source.json
```

The source metadata records information such as:

```text
source URL
retrieval timestamp
HTTP metadata
SHA-256 digest
```

## 6. Transform the WHO Timeline

```bash
python3 scripts/transform_who_covid_timeline.py
```

This converts the downloaded WHO page into structured dated events.

Output includes:

```text
resources/who-covid-timeline/events.tsv
resources/who-covid-timeline/transform.json
```

## 7. Build WHO Historical Evidence

```bash
python3 scripts/build_who_covid_history.py
```

Output:

```text
resources/who-covid-history/
```

This creates event-oriented evidence used by the historical verification route.

## 8. Build the WHO COVID-19 Evidence Graph

```bash
python3 scripts/build_who_covid_kg.py
```

Output:

```text
resources/who-covid-kg/
```

The final WHO build contains:

```text
178 nodes
322 edges
145 evidence statements
```

## 9. Merge the Graph

```bash
python3 scripts/merge_covid_kg.py
```

Output:

```text
resources/covid-kg/nodes.tsv
resources/covid-kg/edges.tsv
```

The final merged build contains:

```text
742 nodes
934 edges
```

## 10. Start Neo4j

```bash
docker compose up -d neo4j
```

Neo4j Browser:

```text
http://localhost:7474
```

Default project credentials:

```text
username: neo4j
password: cvkgdemo
```

## 11. Import the Graph

Build the API image:

```bash
docker compose build api
```

Import the merged graph:

```bash
docker compose run --rm api \
  python import_kg.py \
  --nodes /data/covid-kg/nodes.tsv \
  --edges /data/covid-kg/edges.tsv \
  --clear
```

Expected project-graph result:

```text
Imported 742 nodes and 934 edges.
```

## 12. Start the API

```bash
docker compose up -d api
```

Verify:

```bash
curl -s http://localhost:8000/health
```

Expected:

```json
{"status":"ok"}
```

FastAPI documentation:

```text
http://localhost:8000/docs
```

## Frozen Final Evaluation

The strongest fresh holdout evaluation used a separately frozen implementation and benchmark.

### Final Semantic-Verification Implementation

```text
38a254667e92aa8bbffe9f0220b4d42f057240a4
```

### Frozen Blind-v3 Benchmark Commit

```text
f51534ee57ba21b7a08fbe2c4e176b1c8b13f7e4
```

### Blind-v3 Benchmark File

```text
evaluation/end_to_end_verification_blind_v3_cases.json
```

### Benchmark SHA-256

```text
b2e9b2e93099cf34ad683e451520bcfb531ed84c8a5e4a7f17179aa785a40884
```

The benchmark was committed before its first execution against the final implementation.

## Verify the Benchmark Hash

On macOS:

```bash
shasum -a 256 \
  evaluation/end_to_end_verification_blind_v3_cases.json
```

Expected hash:

```text
b2e9b2e93099cf34ad683e451520bcfb531ed84c8a5e4a7f17179aa785a40884
```

On systems with `sha256sum`:

```bash
sha256sum \
  evaluation/end_to_end_verification_blind_v3_cases.json
```

## Reproduce Blind-v3 Evaluation

Start the system:

```bash
./run.sh
```

Then execute:

```bash
python3 scripts/evaluate_end_to_end_verification.py \
  --cases evaluation/end_to_end_verification_blind_v3_cases.json \
  --output /tmp/end_to_end_verification_blind_v3_reproduction.json
```

The preserved first-run result produced:

```text
79 / 100 correct
79.0% case accuracy
82.4% verification-status accuracy
94.4% evidence-route accuracy
94.7% claim-extraction F1
```

## Important: Reproduction vs. Blind Evaluation

Running the benchmark again does **not** create another blind evaluation.

The benchmark has already been:

```text
executed
inspected
analyzed
used in subsequent research documentation
```

Therefore, later runs should be described as:

```text
reproduction
rerun
regression check
```

rather than:

```text
new blind evaluation
```

The preserved first untouched execution remains the project's final fresh holdout result.

## Preserved Result

The first blind-v3 result was recorded after execution in the repository history.

Result commit:

```text
1ebb8d967dace3b23170898c0e0882543443404b
```

The preserved result should be used when reporting the original untouched evaluation rather than replacing it with a later rerun.

## Development Benchmark

The development/regression benchmark contains:

```text
33 cases
```

and currently reaches:

```text
33 / 33
100%
```

This benchmark was repeatedly used during implementation.

It should therefore be described as:

```text
development accuracy
regression accuracy
```

and not:

```text
holdout accuracy
generalization accuracy
```

## Earlier Holdouts

Several earlier holdout sets were used during system development.

These include:

```text
60-case initial holdout
80-case fresh holdout
blind holdout v2
blind holdout v3
```

Once the results of a benchmark were inspected and used to guide implementation, that benchmark was no longer considered untouched.

The sequence documents system development, but the benchmarks are not interchangeable.

## Semantic Verification Ablation

A historical deterministic checkpoint was later evaluated against the same frozen blind-v3 benchmark.

Deterministic checkpoint:

```text
0a2f07cfe2a5b599c5a3662eb61967a272720c45
```

Semantic-verification checkpoint:

```text
38a254667e92aa8bbffe9f0220b4d42f057240a4
```

Results:

```text
Deterministic: 53.0%
Semantic:      79.0%
Difference:   +26.0 percentage points
```

This is a retrospective paired ablation.

The blind-v3 benchmark had already been observed before the historical deterministic configuration was evaluated.

It is therefore not a second blind experiment.

## Paired Ablation Result

Per-case outcomes were:

```text
Both correct:                52
Semantic only correct:       27
Deterministic only correct:   1
Both incorrect:              20
```

An exact two-sided McNemar test over the 28 discordant cases produced:

```text
p = 2.1606684e-07
```

This result describes the difference between the two system configurations on this fixed benchmark.

It should not be generalized as an independent population-wide performance estimate.

## Evaluation Scripts

The repository includes scripts for:

```text
end-to-end evaluation
specialized regression tests
failure analysis
evaluation summary generation
semantic-ablation comparison
```

Examples include:

```text
scripts/evaluate_end_to_end_verification.py
scripts/analyze_verification_failures.py
scripts/build_evaluation_summary.py
scripts/compare_semantic_ablation.py
```

Specialized verification checks are also included for areas such as:

```text
history
treatment
semantic normalization
origin semantics
response robustness
semantic fallback integration
```

## Evaluation Artifacts

Evaluation files are stored under:

```text
evaluation/
```

They include:

```text
benchmark definitions
preserved result files
failure analysis
evaluation summaries
semantic ablation results
paper-oriented analysis
```

These artifacts are retained separately so that benchmark definitions and observed results can be inspected independently.

## Reproducibility Caveats

### External Sources Can Change

The WHO, ChEMBL, and Monarch sources are externally maintained.

A fresh `--refresh-data` run at a later date may retrieve newer or modified data.

Source metadata and hashes are retained where possible to make such changes observable.

### Docker Images Can Change

The project currently uses container images and Python dependencies that may receive future updates.

For exact long-term reproduction, dependency and container versions should eventually be pinned more strictly.

### Semantic Models Are External Dependencies

The final verification system uses:

```text
BAAI/bge-small-en-v1.5
Xenova/ms-marco-MiniLM-L-6-v2
```

The Docker image downloads these models during build.

### Benchmarks Are Internally Authored

The evaluation sets were created by the project authors.

They provide internal evidence of system behavior but are not independent third-party benchmarks.

### Confidence Is Not Calibrated

The evidence-grounding confidence score is:

```text
calibrated: false
```

Reproducing its numeric values does not make it a probability of factual correctness.

## Recommended Reporting Language

When reporting the final evaluation:

```text
The final system achieved 79.0% case accuracy on a frozen
100-case internally authored holdout benchmark.
```

For the ablation:

```text
A retrospective paired ablation on the same benchmark
increased case accuracy from 53.0% to 79.0% when the
integrated semantic-verification components were added.
```

Avoid describing:

```text
development 100%
```

as generalization performance.

Avoid describing later reruns of blind v3 as new blind tests.

Avoid describing the semantic ablation as an isolated test of the embedding model alone.

## Related Wiki Pages

- [System Architecture](System-Architecture)
- [Knowledge Graph Construction](Knowledge-Graph-Construction)
- [Verification Pipeline](Verification-Pipeline)
- [Evaluation and Results](Evaluation-and-Results)
- [API Reference](API-Reference)
- [Browser Extension](Browser-Extension)