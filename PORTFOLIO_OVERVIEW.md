# Portfolio — Teresa Nascimento

## Positioning

Statistician with applied experience in energy-sector analytics, statistical modeling, Python automation and data workflows. The portfolio is organized around four complementary engineering and analytical capabilities.

## Project map

### 1. GridFlow — Data engineering and energy analytics
Repository: https://github.com/nasc5/gridflow-aneel-data-platform

**Live static demo:** https://nasc5.github.io/gridflow-aneel-data-platform/

**Problem:** public distributed-generation datasets are large, heterogeneous and require reliable ingestion, validation and provenance before analysis.

**Demonstrated capabilities**
- Automated ingestion of public ANEEL MMGD data.
- Source manifests, SHA-256 fingerprints and reproducible transformations.
- Privacy-conscious municipality-month aggregate history.
- Territorial concentration and spatial statistical analysis.
- Automated pipeline execution and testable data preparation.

**Evidence**
- Real-data baseline: https://github.com/nasc5/gridflow-aneel-data-platform/blob/main/docs/real-data-baseline-2026-12.md
- Aggregate history: https://github.com/nasc5/gridflow-aneel-data-platform/blob/main/data/history/aneel_municipality_snapshots.csv

**Important boundary:** the source is a monthly snapshot. Its reference month is not the original connection date, and installed capacity is not actual generation or consumption.

### 2. SolarScope — Statistical modeling and validation
Repository: https://github.com/nasc5/solarscope-statistical-modeling

**Live static demo:** https://nasc5.github.io/solarscope-statistical-modeling/

**Problem:** energy datasets require time-aware validation, transparent baselines and uncertainty assessment to avoid misleading model comparisons.

**Demonstrated capabilities**
- Forecasting baselines and statistical models.
- Rolling-origin temporal validation.
- Paired model comparison and uncertainty procedures.
- Residual diagnostics and stability summaries.
- Empirical profiling of the latest ANEEL snapshot.

**Important boundary:** the persistent historical series currently does not contain the 39 distinct monthly observations required by the configured train/horizon/test design. The project therefore does not claim a validated temporal forecast from that history.

### 3. RegulaDocs — Document intelligence and evidence retrieval
Repository: https://github.com/nasc5/reguladocs-document-intelligence

**Live static demo:** https://nasc5.github.io/reguladocs-document-intelligence/

**Problem:** regulatory analysis requires document-level traceability, page-aware evidence and explicit treatment of uncertainty and conflicting versions.

**Demonstrated capabilities**
- PDF extraction, chunking and document fingerprinting.
- Lexical/BM25 and hybrid ranking experiments.
- Retrieval metrics: Precision@k, Recall@k, MRR, MAP@k and nDCG@k.
- Citation and evidence-lineage evaluation.
- Adversarial prompt-injection test protocols.

**Important boundary:** ranking and lexical heuristics do not prove semantic entailment, legal validity or document authority. Human review remains necessary.

### 4. EnergiaAssist — Python agents, APIs and evaluation
Repository: https://github.com/nasc5/energiaassist-python-agents

**Live static demo:** https://nasc5.github.io/energiaassist-python-agents/

**Problem:** assistants that use tools need bounded orchestration, evidence-aware behavior and measurable safety properties.

**Demonstrated capabilities**
- FastAPI application and local deterministic tools.
- Sequential agent orchestration and validated handoffs.
- Offline evaluation of status, abstention, errors, latency and robustness.
- Evidence fidelity, provenance and claim-adjudication utilities.
- Red-team fixtures and security-oriented regression tests.

**Important boundary:** deterministic and synthetic benchmarks do not establish real-world LLM quality or production safety. External model/API integrations are optional and are not required for the offline evaluation suite.

## Demonstration deployment

The four live links above are free static GitHub Pages demonstrations. They showcase browser-side interactions and selected project evidence; they do not represent hosted FastAPI backends, databases, workers or production services. No paid hosting, API or cloud infrastructure is required for these static pages.

## Engineering and quality practices

Across the repositories, the work emphasizes:
- Automated tests and continuous integration.
- Ruff linting, security/dependency checks and CodeQL where configured.
- Reproducible inputs, explicit seeds and versioned protocols.
- Source provenance and clear separation of real data from synthetic fixtures.
- Documented assumptions, limitations and human-review requirements.
- No mandatory paid API, cloud service or managed infrastructure.

## How to review this portfolio

1. Start with each repository README for installation and architecture.
2. Review the linked evidence and validation documents.
3. Inspect the automated test and quality/security workflows in GitHub Actions.
4. Read each project's scientific/validation protocol before interpreting metrics.
