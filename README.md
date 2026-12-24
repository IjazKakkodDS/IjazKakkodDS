![Ijaz Kakkod | AI/ML Systems Engineer](assets/ijaz-systems.svg)

I specialise in **Artificial Intelligence, Machine Learning and Systems Architecture**. I design and build software systems that combine predictive modelling, multi-agent AI, distributed processing and machine learning infrastructure.

My work covers model development, evaluation, inference, explainability and the engineering infrastructure required to operate these systems. I am particularly interested in how architectural decisions affect computational performance, reliability and the quality of automated decisions.

I have **7+ years of professional experience** across technology, quantitative modelling, actuarial analysis and data analytics, with a **BSc in Actuarial Science** and an **MSc in Data Science & Analytics**.

[Email](mailto:ijazkakkod@gmail.com) · [Repositories](https://github.com/IjazKakkodDS?tab=repositories)

---

## Engineering Portfolio

| System | Engineering Focus | Selected Evidence |
|:---|:---|:---|
| [**AgentX**](https://github.com/IjazKakkodDS/agentx-risk-validation-system) | Multi-agent AI, model validation and governance | 8 of 8 evidence files, 268 passing tests |
| [**Fraud Intelligence**](https://github.com/IjazKakkodDS/transaction-fraud-intelligence-console) | Event-driven architecture and transaction processing | 10M synthetic transactions, ~1,610 tx/s |
| [**AutoML Intelligence**](https://github.com/IjazKakkodDS/ai-automl-app) | ML automation, generative AI and retrieval | 8 workflow modules, 16 API routes |
| [**Insurance Intelligence**](https://github.com/IjazKakkodDS/insurance-claim-severity-xai-system) | Prediction services, explainability and MLOps | 188,318 observations, 132 features |
| [**Credit Risk**](https://github.com/IjazKakkodDS/credit-risk-predictor) | Temporal validation and probability calibration | 1M source-row experiment, 38 passing tests |
| [**Credit Pricing**](https://github.com/IjazKakkodDS/explainable-loan-interest-prediction) | Quantitative modelling and explainable inference | 757,494 processed records, 41 passing tests |

---

## Selected Engineering Systems

### 01. AgentX

**Model validation · Multi-agent workflows · AI governance**

[Repository](https://github.com/IjazKakkodDS/agentx-risk-validation-system) · [Validation evidence](https://github.com/IjazKakkodDS/agentx-risk-validation-system#validation-evidence-snapshot) · [Benchmark methodology](https://github.com/IjazKakkodDS/agentx-risk-validation-system#benchmark-evidence)

When a new model comes up for review, a validator needs to know what changed, which findings warrant investigation and how to trace each finding back to the run that produced it. Assembling that evidence by hand makes comparisons across versions difficult to repeat.

I built AgentX to assemble the evidence for a credit risk model review in one run. The CLI, Streamlit dashboard and FastAPI service all invoke the same seven agents in a fixed order. The reviewer gets a report, the underlying evidence and a record of outstanding risk flags.

**Comparing model versions.** Two models can achieve similar scores while relying on different features. AgentX stores each model's normalised mean SHAP vector in FAISS. Reviewers can retrieve earlier runs with similar feature importance patterns and inspect the differences.

**Keeping the review independent.** Code computes the statistical findings. The language model uses those findings to draft an advisory checklist. If Groq is unavailable, a local fallback uses the same evidence. Each run ends with the status `pending_review`. A human reviewer decides whether to approve the model.

#### Engineering evidence

| Validation agents | Median validation time | Evidence files generated | Tests passed |
|:---:|:---:|:---:|:---:|
| **7** | **≈2.43 s** | **8 of 8** | **268** |

The timing covers three local, in-process `POST /validate` calls on a 5,000-row LendingClub sample. It excludes network latency.

<details>
<summary><strong>View AgentX system architecture</strong></summary>

<p align="center">
  <a href="assets/AgentX-system.svg">
    <img src="assets/AgentX-system.svg" width="640" alt="AgentX runs seven validation agents, compares SHAP profiles in FAISS and uses Groq or a local fallback to prepare evidence for independent review.">
  </a>
</p>

[Open the full-size diagram](https://raw.githubusercontent.com/IjazKakkodDS/IjazKakkodDS/main/assets/AgentX-system.svg)

</details>

<details>
<summary><strong>Validation checks, traceability and test conditions</strong></summary>

#### What changed between runs?

AgentX uses a Kolmogorov-Smirnov test on each numeric feature to flag distribution shifts between reference and incoming data. Separately, FAISS uses inner-product search over normalised SHAP vectors to rank prior models by cosine similarity. These checks let reviewers investigate changes in the input data and in the features the model relies on.

#### What can a reviewer verify?

Each run has an ID linking its findings to drift flags, advisory status, reviewer status and an inventory of evidence files. Local MLflow tracking records metrics, parameters and artefacts. Reviewers can inspect the audit pack in Markdown, HTML or PDF.

#### How was it tested?

| Check | Recorded result |
|:---|:---|
| Automated test suite | 268 passed, 9 deselected, 0 failed |
| Docker smoke test | Health and metrics endpoints passed |
| Median `GET /health` time | ≈2 ms over 30 calls |
| Median `POST /validate` time | ≈2.43 s over 3 calls |

The benchmark used FastAPI TestClient on Windows 11 with Python 3.13.1. The validation sample contained 12 features. The timings describe local execution only.

</details>

`Python` `FastAPI` `Streamlit` `FAISS` `SHAP` `MLflow` `Groq` `Docker` `pytest`

---

### 02. Transaction Fraud Intelligence Console

**Distributed Systems · Machine Learning · High-Volume Processing**

[Repository](https://github.com/IjazKakkodDS/transaction-fraud-intelligence-console) · [Interactive Demo](https://transaction-fraud-intelligence-cons.vercel.app) · [Architecture](assets/Fraud-console.svg) · [Benchmarks](https://github.com/IjazKakkodDS/transaction-fraud-intelligence-console/blob/master/docs/RISK_SCAN_BENCHMARKS.md)

#### Problem

Transaction screening and fraud investigation have competing performance requirements. Portfolio screening prioritises throughput, while investigators require responsive access to individual transactions, supporting evidence and historical decisions.

#### Implementation

I designed a seven-service, event-driven architecture that separates asynchronous portfolio scoring from interactive case investigation.

The scoring engine combines predictive models, deterministic rules, behavioural analysis and graph-based risk signals. Investigation workflows consolidate feature attribution, AI-generated summaries, analyst verdicts and persistent audit events.

Composite database indexes and server-side cursor streaming support the retrieval and export of large transaction portfolios.

#### Performance Evidence

| Metric | Result |
|:---|---:|
| Synthetic transactions processed | **10,000,000** |
| Average scoring throughput | **~1,610 tx/s** |
| Page 1,000 retrieval latency | **379 ms** |
| Streaming export | **1.64 GiB** |
| API restarts during export | **0** |

<details>
<summary><strong>View Fraud Intelligence system architecture</strong></summary>

<p align="center">
  <a href="assets/Fraud-console.svg">
    <img src="assets/Fraud-console.svg" width="640" alt="Fraud Intelligence architecture showing asynchronous portfolio scoring, event-driven risk assessment, analyst investigation and workflow governance.">
  </a>
</p>

[Open the full-size diagram](https://raw.githubusercontent.com/IjazKakkodDS/IjazKakkodDS/main/assets/Fraud-console.svg)

</details>

<details>
<summary><strong>Architecture, scaling and engineering decisions</strong></summary>

#### Workload isolation

Portfolio scoring operates asynchronously, separating long-running computational workloads from interactive investigation requests.

#### Data access

Composite indexing supports deep pagination across persisted scoring results. Server-side cursor streaming avoids loading the entire export into application memory.

#### Risk assessment

Predictive scoring operates alongside behavioural indicators, graph-derived relationships and deterministic controls. Risk tiers determine investigation priority.

#### Investigation accountability

Case dossiers preserve contributing risk factors, supporting evidence, analyst verdicts and workflow history.

#### Scale benchmark

| Measurement | Result |
|:---|---:|
| Transactions processed | 10,000,000 |
| Invalid or skipped rows | 0 |
| Processing duration | ~103 minutes |
| Export time to first byte | 6.987 ms |
| Export duration | 113.63 s |
| Export size | 1.64 GiB |
| API restarts | 0 |

Measurements were obtained through controlled synthetic portfolio benchmarks.

</details>

`Python` `FastAPI` `PostgreSQL` `Redis` `Redpanda` `Next.js` `Docker` `n8n`

---

### 03. AutoML Intelligence Platform

**Machine learning infrastructure · Generative AI · Workflow orchestration**

[Repository](https://github.com/IjazKakkodDS/ai-automl-app) · [Application walkthrough](https://github.com/IjazKakkodDS/ai-automl-app/blob/main/docs/evidence/visual_evidence_inventory.md) · [Benchmark report](https://github.com/IjazKakkodDS/ai-automl-app/blob/main/docs/evidence/benchmark_report.md)

Machine learning experiments often span notebooks, preprocessing scripts, training routines and reporting tools. When a transformation changes or a model underperforms, tracing the result back to an earlier processing stage can require reconstructing the experiment.

I built a modular machine learning platform that gives analysts control over each stage of an experiment, from raw CSV ingestion to model evaluation, forecasting and report generation. Eight specialist modules operate behind a FastAPI backend and a Next.js interface.

**Controlling execution.** Analysts can inspect intermediate datasets, select candidate models, choose evaluation metrics and rerun individual stages. An optional orchestrator coordinates a predefined sequence of operations for repeatable workflows.

**Separating machine learning from language model inference.** A local retrieval layer uses sentence embeddings and FAISS to identify relevant document passages. Ollama generates contextual summaries from the retrieved material. Data preparation, model training, evaluation and forecasting remain available when the language model service is offline.

**Identifying performance bottlenecks.** Stage-level profiling on the Telco Customer Churn dataset showed that exploratory analysis took substantially longer than preprocessing or logistic regression training. Generating and serialising visualisations accounted for the largest measured processing cost, identifying where optimisation would have the greatest initial value.

#### Engineering evidence

| Workflow modules | API routes | Frontend pages | Tests passed |
|:---:|:---:|:---:|:---:|
| **8** | **16** | **10** | **57** |

<details>
<summary><strong>View AutoML Intelligence system architecture</strong></summary>

<p align="center">
  <a href="assets/AutoML-system.svg">
    <img src="assets/AutoML-system.svg" width="640" alt="AutoML Intelligence architecture showing independently callable machine learning stages, optional workflow orchestration, local FAISS retrieval, Ollama inference and report generation.">
  </a>
</p>

[Open the full-size diagram](https://raw.githubusercontent.com/IjazKakkodDS/IjazKakkodDS/main/assets/AutoML-system.svg)

</details>

<details>
<summary><strong>Workflow execution, retrieval and performance analysis</strong></summary>

#### Independent workflow execution

The backend exposes individual operations for preprocessing, exploratory analysis, feature engineering, model training, evaluation, forecasting and AI-assisted analysis.

A separate orchestration module coordinates multiple stages through a single API request. Individual endpoints remain available for targeted experimentation and debugging.

#### Retrieval-augmented generation

The retrieval layer uses `all-MiniLM-L6-v2` to encode documents and queries into 384-dimensional vectors. A local FAISS index performs nearest-neighbour search over document embeddings.

Retrieved passages provide context for local language model inference through Ollama.

The retrieval and generation services operate without a managed vector database or external language model API.

#### Dependency isolation

The machine learning workflow and the generative AI layer have separate runtime dependencies. When Ollama is unavailable, language-model-dependent requests return an error while the core analytical stages remain operational.

#### Experiment outputs

The platform writes intermediate datasets, trained model files, feature attribution plots, evaluation results and forecasts to local storage.

The report assembler combines analytical outputs into downloadable HTML and PDF reports.

#### Performance profiling

| Processing stage | Median execution time |
|:---|---:|
| Data preprocessing | 231 ms |
| Logistic regression training | 818 ms |
| Exploratory analysis | 94,229 ms |

Measurements were collected through local, in-process execution using the Telco Customer Churn dataset.

Pairplots, categorical countplots and figure serialisation contributed substantially to exploratory analysis latency. The profiling results identified visualisation generation as the primary optimisation target.

#### Testing and verification

| Verification area | Recorded evidence |
|:---|:---|
| Automated test suite | 57 passed, 3 skipped, 0 failed |
| FastAPI integration tests | 20 |
| Docker smoke tests | Backend and frontend |
| Visual evidence | 15 screenshots and generated ML artefacts |

</details>

`Python` `FastAPI` `scikit-learn` `FAISS` `Ollama` `Sentence Transformers` `Next.js` `Docker` `pytest`

---

### 04. Insurance Decision Intelligence Platform

**Predictive systems · Explainable AI · Model lifecycle management**

[Repository](https://github.com/IjazKakkodDS/insurance-claim-severity-xai-system) · [Interactive demo](https://insurance-claim-severity-xai-system.vercel.app/) · [Engineering case study](https://github.com/IjazKakkodDS/insurance-claim-severity-xai-system/blob/main/docs/PORTFOLIO_CASE_STUDY.md)

An insurance analyst reviewing a claim needs to understand the estimated loss, the factors driving that estimate and how sensitive the assessment is to changes in the available information. The engineering team also needs to establish which model produced the estimate and whether its behaviour has changed since deployment.

I built a claim severity assessment platform that connects individual predictions to feature-level explanations, model version history and distribution monitoring. The system estimates the magnitude of a loss given a claim, assigns a risk band and presents the evidence supporting the assessment.

**Investigating individual predictions.** Analysts can inspect the features contributing to a severity estimate, modify selected inputs and compare the resulting predictions and feature contributions. This allows them to examine how the model responds to alternative claim scenarios without retraining it.

**Controlling model deployment.** A versioned production pointer determines which model the inference service loads at startup. Promotion and rollback events are recorded in a separate history log, allowing operators to identify the active model and trace previous deployment decisions.

**Separating inference from monitoring.** Prediction and explanation requests operate independently of distribution analysis and report generation. Monitoring services compare recorded predictions against baseline statistics and surface changes that warrant investigation.

#### Engineering evidence

| Dataset observations | Predictive features | Candidate models evaluated |
|:---:|:---:|:---:|
| **188,318** | **132** | **5** |

The modelling workflow uses the Allstate Claims Severity dataset. Prediction and explanation latency are recorded separately for runtime analysis.

<details>
<summary><strong>View Insurance Intelligence system architecture</strong></summary>

<p align="center">
  <a href="assets/Insurance-system.svg">
    <img src="assets/Insurance-system.svg" width="640" alt="Insurance claim severity architecture showing model training, experiment tracking, version-controlled deployment, prediction, SHAP explanations, drift monitoring and rollback history.">
  </a>
</p>

[Open the full-size diagram](https://raw.githubusercontent.com/IjazKakkodDS/IjazKakkodDS/main/assets/Insurance-system.svg)

</details>

<details>
<summary><strong>Inference, explainability and model lifecycle controls</strong></summary>

#### Prediction and explanation services

Incoming claim data is validated against the API schema and transformed through the persisted feature engineering pipeline.

The selected model estimates claim severity. A separate explanation service computes feature contributions using SHAP, allowing analysts to inspect positive and negative contributions to individual predictions.

Prediction and explanation timings are logged independently to measure the computational cost of producing explanations.

#### Scenario analysis

Analysts can modify individual claim characteristics and compare the resulting severity estimates, risk bands and feature attributions.

These comparisons describe the model's sensitivity to input changes. They do not establish causal relationships between claim characteristics and actual losses.

#### Model development and evaluation

Five candidate models were assessed under consistent cross-validation conditions using the Allstate Claims Severity dataset.

- Linear Regression
- Ridge Regression
- Random Forest
- Gradient Boosting
- XGBoost

XGBoost achieved the lowest recorded mean absolute error and the highest coefficient of determination among the evaluated candidates.

| Evaluation metric | Recorded result |
|:---|---:|
| Mean absolute error | 1,190.07 |
| Root mean squared error | 1,864.94 |
| Coefficient of determination | 0.5738 |

#### Experiment tracking and deployment

DVC manages dataset and pipeline versioning. MLflow records experiment parameters, evaluation metrics, model artefacts and registration history.

Three file-based records connect model development to the serving environment.

| Lifecycle artefact | Responsibility |
|:---|:---|
| `registry_metadata.json` | Registered model attributes and registration state |
| `production_model_pointer.json` | Model version selected for inference |
| `model_version_history.json` | Chronological promotion and rollback history |

The inference service resolves the selected model through the production pointer at startup. Runtime prediction requests do not require a live MLflow connection.

#### Monitoring and operational review

Prediction logs and baseline statistics support distribution analysis and drift assessment.

Evidently generates structured monitoring reports. A separate stability assessment translates observed changes into escalation guidance for operators.

| Monitoring capability | Engineering purpose |
|:---|:---|
| Distribution comparison | Identify changes relative to reference behaviour |
| Drift detection | Surface shifts requiring investigation |
| Stability assessment | Consolidate monitoring signals |
| Version history | Trace model changes and rollback events |
| Latency instrumentation | Measure prediction and explanation costs separately |

#### Engineering trade-offs

Computing explanations at request time introduces additional latency but enables interactive investigation of individual claims.

Maintaining a file-based production pointer removes the serving layer's dependency on a live model registry. It also requires explicit coordination between model registration, promotion and the version loaded by the inference service.

</details>

`Python` `FastAPI` `MLflow` `DVC` `Evidently` `SHAP` `XGBoost` `Next.js` `Docker`

---

## Quantitative Engineering

### 05. Credit Risk Evaluation

**Temporal Validation · Probability Calibration · Statistical Learning**

[Repository](https://github.com/IjazKakkodDS/credit-risk-predictor)

Credit risk models can produce misleading evaluation results when future information enters training data or classification thresholds are selected using final test outcomes.

I implemented a temporal validation workflow with explicit feature availability controls, separate training and calibration partitions, probability calibration and an untouched final test partition.

| Metric | Result |
|:---|---:|
| Largest training experiment, source rows | **1,000,000** |
| Usable resolved outcomes at that scale | **571,494** |
| Calibration Brier score before calibration | **0.2096** |
| Calibration Brier score after calibration | **0.1470** |
| Untouched-test calibrated Brier score | **0.1470** |
| Automated tests passed | **38** |

Calibration metrics refer to the canonical 100,000-source-row validation experiment.

`Python` `scikit-learn` `Probability Calibration` `Temporal Validation` `CI/CD`

---

### 06. Explainable Credit Pricing

**Quantitative Modelling · Feature Attribution · Inference Engineering**

[Repository](https://github.com/IjazKakkodDS/explainable-loan-interest-prediction)

I developed a credit pricing system to estimate historical lending rates and explain the contribution of individual borrower characteristics.

The modelling workflow excludes the platform's loan sub-grade to reduce target leakage. The serving layer supports individual predictions, batch inference and feature attribution through a containerised API.

| Metric | Result |
|:---|---:|
| Processed records | **757,494** |
| Holdout observations | **151,499** |
| Holdout RMSE | **0.9795 percentage points** |
| Holdout R² | **0.9506** |
| Automated tests passed | **41** |

`Python` `FastAPI` `XGBoost` `SHAP` `Docker` `pytest`

---

## Technical Expertise

| Discipline | Technologies & Methods |
|:---|:---|
| **Programming** | Python, SQL, TypeScript, JavaScript, R, Bash |
| **Artificial Intelligence** | Multi-agent systems, LLMs, RAG, semantic retrieval, LangChain, Ollama, FAISS, ChromaDB |
| **Machine Learning** | Statistical learning, ensemble methods, feature engineering, probability calibration, model evaluation and explainability |
| **Systems Architecture** | Event-driven architecture, asynchronous processing, distributed services, caching and performance engineering |
| **Quantitative Computing** | Statistical inference, forecasting, Monte Carlo simulation and mathematical optimisation |
| **Scientific Computing** | NumPy, pandas, SciPy, statsmodels, scikit-learn, TensorFlow, XGBoost, Optuna |
| **Backend Engineering** | FastAPI, Flask, REST APIs, database design |
| **Frontend Engineering** | Next.js, React, TypeScript, Streamlit |
| **Data Infrastructure** | PostgreSQL, Redis, SQLite, Redpanda, Kafka-compatible APIs |
| **MLOps** | MLflow, DVC, Evidently, model registries, experiment tracking and drift monitoring |
| **Cloud & Infrastructure** | AWS EC2, S3, Elastic Beanstalk, Docker, Docker Compose |
| **Testing & Automation** | pytest, GitHub Actions, CI/CD, n8n |

---

## Education

**MSc Data Science & Analytics**  
Brunel University London, United Kingdom

**BSc Actuarial Science**  
Curtin University, Australia

---

## Professional Certifications

| Certification | Issuing Organisation | Year |
|:---|:---|:---:|
| **AI Engineer for Developers Associate** | DataCamp | 2026 |
| **Data Scientist: Machine Learning Specialist** | Codecademy | 2024 |
| **Google Advanced Data Analytics Professional Certificate** | Google | 2023 |

---

[Email](mailto:ijazkakkod@gmail.com) · [GitHub](https://github.com/IjazKakkodDS)
