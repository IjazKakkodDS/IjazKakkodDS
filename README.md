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
    <img src="assets/Fraud-console.svg" width="640" alt="Portfolio scans and transaction events feed a prioritised investigation queue. Analysts review case evidence, record verdicts and track follow-up workflows.">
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

**Machine Learning Infrastructure · Generative AI · Workflow Automation**

[Repository](https://github.com/IjazKakkodDS/ai-automl-app) · [Architecture](https://github.com/IjazKakkodDS/ai-automl-app/blob/main/docs/assets/diagrams/02_system_architecture.svg) · [Application Walkthrough](https://github.com/IjazKakkodDS/ai-automl-app/blob/main/docs/evidence/visual_evidence_inventory.md)

#### Problem

Machine learning experimentation frequently spans disconnected notebooks, preprocessing scripts, training pipelines and reporting applications. This complicates reproducibility, comparative evaluation and performance analysis.

#### Implementation

I developed a modular analytical platform that exposes eight workflow modules through 16 FastAPI routes and a Next.js interface.

Individual stages support independent execution and inspection. The generative AI layer combines sentence embeddings, FAISS retrieval and local language model inference through Ollama.

Stage-level benchmarking identified visualisation generation as the dominant computational bottleneck in the Telco Churn workflow.

| Workflow Modules | API Routes | Frontend Pages | Tests Passed |
|:---:|:---:|:---:|:---:|
| **8** | **16** | **10** | **57** |

<details>
<summary><strong>Architecture, performance profiling and engineering decisions</strong></summary>

#### Modular execution

Data preparation, exploratory analysis, feature engineering, training, evaluation, forecasting, AI-assisted analysis and orchestration operate through distinct workflow modules.

#### Retrieval and generation

SentenceTransformer embeddings and FAISS similarity search retrieve relevant documents for local language model inference.

#### Performance investigation

The application was benchmarked at individual processing stages using synthetic control data and a public Telco Customer Churn dataset.

| Processing Stage | Median Execution Time |
|:---|---:|
| Preprocessing | 231 ms |
| Logistic regression training | 818 ms |
| Exploratory analysis | 94,229 ms |

Visualisation generation, including pairplots, categorical countplots and figure serialisation, accounted for the largest measured processing cost.

The benchmark identified report generation as the primary candidate for performance optimisation.

#### Verification

- 57 passing automated tests
- 20 FastAPI integration tests
- Backend and frontend Docker smoke tests
- 15 screenshots and generated ML artefacts

Latency measurements were obtained using local in-process execution.

</details>

`Python` `FastAPI` `FAISS` `Ollama` `Sentence Transformers` `Next.js` `Docker`

---

### 04. Insurance Decision Intelligence Platform

**Predictive Systems · Explainable AI · Model Lifecycle Management**

[Repository](https://github.com/IjazKakkodDS/insurance-claim-severity-xai-system) · [Interactive Demo](https://insurance-claim-severity-xai-system.vercel.app/) · [Architecture](https://github.com/IjazKakkodDS/insurance-claim-severity-xai-system/blob/main/docs/architecture/01_system_at_a_glance.svg) · [Engineering Case Study](https://github.com/IjazKakkodDS/insurance-claim-severity-xai-system/blob/main/docs/PORTFOLIO_CASE_STUDY.md)

#### Problem

Insurance claim assessment requires reliable loss estimates, transparent explanations and the ability to investigate changes in model behaviour. Maintaining these capabilities introduces additional challenges around inference latency, reproducibility and model version control.

#### Implementation

I designed a decision-support platform that separates prediction and explanation requests from monitoring, reporting and model lifecycle operations.

The application supports individual claim assessment, feature attribution and interactive scenario analysis. A custom production model pointer connects registered model versions to the serving layer, with promotion history and rollback traceability.

Prediction and explanation latency are recorded independently to support runtime performance analysis.

| Training Records | Predictive Features | Candidate Models |
|:---:|:---:|:---:|
| **188,318** | **132** | **5** |

<details>
<summary><strong>Architecture, model selection and lifecycle management</strong></summary>

#### Runtime architecture

Prediction and explanation requests operate separately from monitoring and governance workloads.

This allows computationally intensive distribution analysis and report generation to remain outside the primary prediction workflow.

#### Model lifecycle

MLflow tracks experiment history, parameters, evaluation metrics and registered models. DVC supports dataset versioning and reproducible training.

A custom version history and production pointer provide traceability between registered models and the model selected for inference.

#### Explainability

SHAP supports individual prediction explanations, global feature importance and attribution comparisons across alternative scenarios.

#### Comparative model evaluation

Five candidate algorithms were assessed using consistent cross-validation conditions.

- Linear Regression
- Ridge Regression
- Random Forest
- Gradient Boosting
- XGBoost

XGBoost was selected following comparative evaluation.

| Evaluation Metric | Result |
|:---|---:|
| Mean Absolute Error | 1,190.07 |
| Root Mean Squared Error | 1,864.94 |
| Coefficient of Determination | 0.5738 |

#### Engineering trade-offs

Computing explanations at request time introduces additional latency but supports interactive investigation of individual predictions. Prediction and explanation timings are therefore recorded independently.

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
