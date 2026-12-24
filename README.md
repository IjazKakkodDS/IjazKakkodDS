![Ijaz Kakkod | AI/ML Systems Engineer](assets/ijaz-systems.svg)

I build AI and machine learning systems that support complex decisions, from validating credit risk models and investigating suspicious transactions to estimating insurance losses and automating machine learning experiments.

My work spans **artificial intelligence, machine learning and systems architecture**. I develop predictive models, retrieval systems, multi-agent workflows, inference services and event-driven applications. I am particularly interested in how systems behave under computational load, how failures propagate across services and how automated decisions can be explained and independently reviewed.

I have **7+ years of professional experience** across technology, quantitative modelling, actuarial analysis and data analytics. My academic background combines a **BSc in Actuarial Science** with an **MSc in Data Science & Analytics**.

[Email](mailto:ijazkakkod@gmail.com) · [Repositories](https://github.com/IjazKakkodDS?tab=repositories)

---

## Engineering Portfolio

| System | Engineering focus | Selected evidence |
|:---|:---|:---|
| [**AgentX**](https://github.com/IjazKakkodDS/agentx-risk-validation-system) | Multi-agent model validation and governance | 7 agents, 8 evidence files, 268 passing tests |
| [**Fraud Intelligence**](https://github.com/IjazKakkodDS/transaction-fraud-intelligence-console) | Event-driven processing and investigation workflows | 10M synthetic transactions, ~1,610 transactions/s |
| [**AutoML Intelligence**](https://github.com/IjazKakkodDS/ai-automl-app) | ML infrastructure, orchestration and retrieval | 8 workflow modules, 16 API routes |
| [**Insurance Intelligence**](https://github.com/IjazKakkodDS/insurance-claim-severity-xai-system) | Explainable inference and model lifecycle management | 188,318 observations, 132 features |
| [**Credit Risk**](https://github.com/IjazKakkodDS/credit-risk-predictor) | Temporal validation and probability calibration | 1M source-row experiment, 571,494 resolved outcomes |
| [**Credit Pricing**](https://github.com/IjazKakkodDS/explainable-loan-interest-prediction) | Quantitative modelling and explainable inference | 757,494 processed records, 41 passing tests |

---

## Selected Engineering Systems

### 01. AgentX

**Model validation · Multi-agent workflows · AI governance**

[Repository](https://github.com/IjazKakkodDS/agentx-risk-validation-system) · [Validation evidence](https://github.com/IjazKakkodDS/agentx-risk-validation-system#validation-evidence-snapshot) · [Benchmark methodology](https://github.com/IjazKakkodDS/agentx-risk-validation-system#benchmark-evidence)

When a new model comes up for review, a validator needs to establish what changed, which findings warrant investigation and how to trace each finding back to the run that produced it. Assembling that evidence across separate tools makes comparisons between model versions difficult to reproduce.

I built AgentX to consolidate credit risk model validation into a single, repeatable workflow. A command-line interface, Streamlit dashboard and FastAPI service invoke the same seven specialist agents in a fixed sequence.

**Comparing model behaviour.** Two models can achieve similar predictive performance while relying on different features. AgentX stores each model's normalised mean SHAP vector in a FAISS index. Reviewers can retrieve earlier models with similar attribution profiles and investigate differences in their behaviour.

**Maintaining independent review.** Statistical checks produce the underlying findings. A language model uses those findings to prepare an advisory checklist, with a local fallback when Groq is unavailable. Each run ends with the status `pending_review`. Model approval remains an independent human decision.

#### Engineering evidence

| Validation agents | Median validation time | Evidence files generated | Tests passed |
|:---:|:---:|:---:|:---:|
| **7** | **≈2.43 s** | **8 of 8** | **268** |

Validation timing covers three local, in-process requests on a 5,000-row LendingClub sample and excludes network latency.

<details>
<summary><strong>View AgentX system architecture</strong></summary>

<p align="center">
  <a href="assets/AgentX-system.svg">
    <img src="assets/AgentX-system.svg" width="640" alt="AgentX validation architecture showing seven specialist agents, FAISS model comparison, advisory inference, evidence generation and independent human review.">
  </a>
</p>

[Open the full-size diagram](https://raw.githubusercontent.com/IjazKakkodDS/IjazKakkodDS/main/assets/AgentX-system.svg)

</details>

<details>
<summary><strong>Validation checks, traceability and test conditions</strong></summary>

#### Validation workflow

| Component | Responsibility |
|:---|:---|
| Data validation | Assess missing values, duplicates and class balance |
| Performance evaluation | Measure predictive performance across classification metrics |
| Feature attribution | Compute SHAP values and model-level attribution profiles |
| Drift detection | Identify distribution shifts in numeric features |
| Historical comparison | Retrieve models with similar attribution profiles |
| Compliance advisory | Prepare an evidence-grounded review checklist |
| Report generation | Consolidate findings and supporting evidence |

#### Historical model comparison

AgentX applies a Kolmogorov-Smirnov test to numeric features to identify distribution shifts between reference and incoming data.

Separately, FAISS performs inner-product search over normalised SHAP vectors to rank historical models by cosine similarity. These mechanisms support investigation of changes in both input distributions and model behaviour.

#### Evidence and governance

Each validation run has a unique identifier linking its findings to risk flags, advisory status, reviewer status and an inventory of evidence files.

Local MLflow tracking records metrics, parameters and artefacts. Reviewers can inspect the audit pack in Markdown, HTML or PDF.

#### Testing and verification

| Check | Recorded result |
|:---|:---|
| Automated test suite | 268 passed, 9 deselected, 0 failed |
| Docker smoke test | Health and metrics endpoints passed |
| Median `GET /health` time | ≈2 ms over 30 calls |
| Median `POST /validate` time | ≈2.43 s over 3 calls |

The benchmark used FastAPI TestClient on Windows 11 with Python 3.13.1. The validation sample contained 12 features.

</details>

`Python` `FastAPI` `Streamlit` `FAISS` `SHAP` `MLflow` `Groq` `Docker` `pytest`

---

### 02. Transaction Fraud Intelligence Console

**Distributed systems · Event-driven architecture · Fraud analytics**

[Repository](https://github.com/IjazKakkodDS/transaction-fraud-intelligence-console) · [Interactive demo](https://transaction-fraud-intelligence-cons.vercel.app) · [Benchmark methodology](https://github.com/IjazKakkodDS/transaction-fraud-intelligence-console/blob/master/docs/RISK_SCAN_BENCHMARKS.md)

Screening millions of transactions and investigating an individual fraud alert place different demands on a system. Portfolio screening requires sustained throughput, while investigators need responsive access to transaction history, risk indicators and supporting evidence.

I built a fraud investigation platform that separates asynchronous portfolio scoring from interactive case review. A seven-service local architecture combines event processing, predictive scoring, behavioural analysis, graph-based risk signals and analyst decision workflows.

**Scaling data retrieval.** During a five-million-transaction benchmark, the original export implementation timed out after approximately 26 minutes without returning its first byte. I separated bulk export from UI pagination and implemented server-side cursor streaming with bounded batches. A subsequent ten-million-transaction benchmark exported 1.64 GiB in 113.63 seconds without an API restart.

**Prioritising investigations.** The scoring engine combines model predictions with deterministic rules and behavioural evidence. Risk tiers determine investigation priority. Analysts can inspect contributing features, review case evidence and record decisions through a persistent investigation workflow.

**Handling service failures.** Separate scoring and investigation consumers allow independent retries. An unavailable language model produces a recorded investigation failure state, preserving visibility into incomplete advisory work.

#### Engineering evidence

| Transactions processed | Scoring throughput | Page 1,000 latency | Streaming export |
|:---:|:---:|:---:|:---:|
| **10,000,000** | **~1,610 tx/s** | **379 ms** | **1.64 GiB** |

Results were recorded using a controlled synthetic transaction portfolio in the local benchmark environment.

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
<summary><strong>Scaling challenges and engineering decisions</strong></summary>

#### Portfolio processing

Portfolio scans run as asynchronous jobs. Transactions are processed in batches, with scoring results persisted in PostgreSQL for subsequent investigation, filtering and export.

#### Event-driven processing

Redpanda provides the event broker for transaction processing. Separate consumers handle scoring and investigation workloads, with Redis supporting deduplication.

This separation allows retry behaviour and processing failures to be handled independently.

#### Database performance

At 7.5 million transactions, result queries required expensive sorting across large result sets.

Composite indexes aligned with the filtering and ordering requirements of the investigation interface reduced the work required for deep pagination. Page 1,000 was subsequently retrieved in 379 ms against the ten-million-row benchmark.

| Engineering challenge | Implementation |
|:---|:---|
| Long-running portfolio scans | Asynchronous batch processing |
| Expensive result sorting | Composite ordered PostgreSQL indexes |
| Large export memory pressure | Server-side cursor streaming |
| Duplicate transaction processing | Redis-backed deduplication |
| Investigation service failures | Independent retries and recorded failure states |
| Missing workflow acknowledgements | Callback and reliability monitoring |

#### Investigation and governance

Individual cases preserve risk indicators, feature contributions, supporting evidence, analyst verdicts and workflow history.

An n8n integration supports downstream workflow dispatch and callback tracking. Missing callbacks are surfaced through reliability monitoring.

</details>

<details>
<summary><strong>Performance benchmarks and execution conditions</strong></summary>

| Measurement | Recorded result |
|:---|---:|
| Synthetic transactions processed | 10,000,000 |
| Invalid or skipped rows | 0 |
| Approximate processing duration | 103 minutes |
| Average scoring throughput | ~1,610 transactions/s |
| Page 1,000 retrieval latency | 379 ms |
| Export time to first byte | 6.987 ms |
| Export duration | 113.63 s |
| Export size | 1.64 GiB |
| API restarts during export | 0 |

The local Docker Compose environment supports asynchronous event processing, local language model inference and workflow automation.

The hosted demonstration uses synchronous scoring and supports interactive investigation and smaller synthetic portfolio scans.

The benchmark measures processing, retrieval and export performance. It does not establish fraud detection accuracy or production workload capacity.

</details>

`Python` `FastAPI` `PostgreSQL` `Redis` `Redpanda` `Next.js` `TypeScript` `Docker` `n8n`

---

### 03. AutoML Intelligence Platform

**Machine learning infrastructure · Generative AI · Workflow orchestration**

[Repository](https://github.com/IjazKakkodDS/ai-automl-app) · [Application walkthrough](https://github.com/IjazKakkodDS/ai-automl-app/blob/main/docs/evidence/visual_evidence_inventory.md) · [Benchmark report](https://github.com/IjazKakkodDS/ai-automl-app/blob/main/docs/evidence/benchmark_report.md)

Machine learning experiments often span notebooks, preprocessing scripts, training routines and reporting tools. When a transformation changes or a model underperforms, tracing the result back to an earlier processing stage can require reconstructing the experiment.

I built a modular machine learning platform that gives analysts control over each stage of an experiment, from raw CSV ingestion to model evaluation, forecasting and report generation. Eight specialist modules operate behind a FastAPI backend and a Next.js interface.

**Controlling execution.** Analysts can inspect intermediate datasets, select candidate models, choose evaluation metrics and rerun individual stages. An optional orchestrator coordinates a predefined sequence of operations for repeatable workflows.

**Managing external dependencies.** A local retrieval layer uses sentence embeddings and FAISS to identify relevant document passages. Ollama generates contextual summaries from the retrieved material. Data preparation, model training, evaluation and forecasting remain available when the language model service is offline.

**Identifying computational bottlenecks.** Stage-level profiling on the Telco Customer Churn dataset identified exploratory analysis as the dominant processing cost. Generating and serialising visualisations took substantially longer than preprocessing or model training, establishing a clear optimisation priority.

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

#### Modular execution

The backend exposes independent operations for preprocessing, exploratory analysis, feature engineering, model training, evaluation, forecasting and AI-assisted analysis.

A separate orchestration module coordinates multiple stages through a single API request. Individual endpoints remain available for targeted experimentation and debugging.

#### Retrieval-augmented generation

The retrieval layer uses `all-MiniLM-L6-v2` to encode documents and queries into 384-dimensional vectors.

A local FAISS index performs nearest-neighbour search over document embeddings. Retrieved passages provide context for language model inference through Ollama.

The implementation operates without a managed vector database or external language model API.

#### Dependency isolation

The analytical workflow and generative AI layer have separate runtime dependencies.

When Ollama is unavailable, language-model-dependent requests return an error while core machine learning operations remain available.

#### Experiment outputs

The platform writes intermediate datasets, trained model files, feature attribution plots, evaluation results and forecasts to local storage.

A report assembler combines analytical outputs into downloadable HTML and PDF reports.

#### Performance profiling

| Processing stage | Median execution time |
|:---|---:|
| Data preprocessing | 231 ms |
| Logistic regression training | 818 ms |
| Exploratory analysis | 94,229 ms |

Measurements were collected through local, in-process execution using the Telco Customer Churn dataset.

Pairplots, categorical countplots and figure serialisation contributed substantially to exploratory analysis latency.

The profiling results identify visualisation generation as the primary optimisation target for this workload.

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

The selected model estimates claim severity. A separate explanation service computes SHAP contributions, allowing analysts to inspect positive and negative contributions to individual predictions.

Prediction and explanation timings are logged independently to measure the computational cost of producing explanations.

#### Scenario analysis

Analysts can modify individual claim characteristics and compare the resulting severity estimates, risk bands and feature attributions.

These comparisons describe the model's sensitivity to input changes. They do not establish causal relationships between claim characteristics and actual losses.

#### Model development and evaluation

Five candidate models were assessed under consistent cross-validation conditions using the Allstate Claims Severity dataset.

- Linear regression
- Ridge regression
- Random forest
- Gradient boosting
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

**Statistical learning · Temporal validation · Probability calibration**

[Repository](https://github.com/IjazKakkodDS/credit-risk-predictor)

A credit risk model can discriminate between borrowers while producing unreliable default probabilities. Evaluation can also become misleading when training data contains information unavailable at application time or when later observations influence earlier predictions.

I developed a credit default modelling workflow that restricts features to application-time information and separates training, probability calibration and final evaluation chronologically.

**Preventing information leakage.** An explicit feature availability policy excludes information that would become available only after a lending decision. The final test period remains isolated from model fitting, calibration and threshold selection.

**Evaluating probability quality.** I applied Platt calibration to a logistic regression model and measured its effect on probability accuracy. On the untouched test partition of the 100,000-source-row experiment, calibration reduced the Brier score from 0.2130 to 0.1470. Lower values indicate more accurate probability estimates.

#### Engineering evidence

| Largest source sample | Resolved outcomes | Automated tests passed |
|:---:|:---:|:---:|
| **1,000,000** | **571,494** | **38** |

<details>
<summary><strong>Temporal validation, calibration and scale experiments</strong></summary>

#### Feature availability

The modelling workflow uses 27 leakage-screened input features, producing 103 transformed features.

Feature eligibility is determined by the information available at the intended prediction time.

#### Temporal partitioning

The canonical 100,000-source-row experiment produced 87,892 usable observations.

| Partition | Observations | Purpose |
|:---|---:|:---|
| Training | 52,735 | Estimate model parameters |
| Calibration | 17,578 | Calibrate probabilities and select the analytical threshold |
| Final test | 17,579 | Evaluate performance on later observations |

#### Probability calibration

| Evaluation partition | Uncalibrated Brier score | Calibrated Brier score |
|:---|---:|---:|
| Calibration | 0.2096 | 0.1470 |
| Untouched test | 0.2130 | 0.1470 |

The analytical classification threshold of 0.20 was selected using the calibration partition. An operational lending threshold would additionally require explicit assumptions about financial exposure, error costs and risk appetite.

#### Scale experiments

| Requested source rows | Usable outcomes | Test ROC-AUC | Calibrated test Brier score |
|:---|---:|---:|---:|
| 100,000 | 87,892 | 0.7322 | 0.1470 |
| 1,000,000 | 571,494 | 0.6955 | 0.1588 |

The larger experiment demonstrates the importance of evaluating probability quality and discrimination across different data populations. Increasing the sample size alone did not improve the recorded validation results.

</details>

`Python` `scikit-learn` `Logistic Regression` `Probability Calibration` `Temporal Validation` `CI/CD`

---

### 06. Explainable Credit Pricing

**Quantitative modelling · Feature attribution · Inference engineering**

[Repository](https://github.com/IjazKakkodDS/explainable-loan-interest-prediction)

Estimating a historical lending rate becomes artificially easy when the input data contains variables that already encode the lender's pricing decision. A useful assessment also requires a way to inspect which borrower characteristics influenced the estimate.

I developed a credit pricing system that estimates historical LendingClub interest rates and exposes individual predictions, ranked feature contributions and batch scoring through a containerised API.

**Controlling target leakage.** The modelling workflow excludes the platform's loan sub-grade because it directly encodes the lender's interest-rate tier. The model is evaluated using the remaining engineered borrower features.

**Making predictions inspectable.** The explanation service returns the eight most influential feature contributions, including their direction and magnitude. A Streamlit interface allows reviewers to examine individual records and submit portfolios for batch scoring.

#### Engineering evidence

| Processed records | Holdout observations | Automated tests passed |
|:---:|:---:|:---:|
| **757,494** | **151,499** | **41** |

<details>
<summary><strong>Model evaluation, explanation and inference benchmarks</strong></summary>

#### Predictive evaluation

The selected XGBoost regression model uses 25 encoded features.

| Evaluation metric | Recorded result |
|:---|---:|
| Holdout root mean squared error | 0.9795 percentage points |
| Holdout coefficient of determination | 0.9506 |

The objective is to estimate historical lending rates. The system does not determine credit approval or establish an optimal lending policy.

#### Inference architecture

A FastAPI service separates model execution from the review interface. Typed input contracts validate requests before inference.

| Endpoint | Responsibility |
|:---|:---|
| `/predict` | Estimate an individual interest rate |
| `/explain` | Return ranked feature contributions |
| `/batch-predict` | Process multiple borrower records while preserving input order |

The batch endpoint accepts up to 10,000 records per request.

#### Local benchmark evidence

| Operation | Recorded result |
|:---|---:|
| Batch prediction API, 100 records | 0.18 ms per record |
| SHAP attribution, 100 records | 0.19 ms per record |

The API measurements describe local, in-process execution. They exclude external network latency.

</details>

`Python` `FastAPI` `XGBoost` `SHAP` `Streamlit` `Docker` `pytest`

---

## Technical Expertise

| Discipline | Technologies and methods |
|:---|:---|
| **Programming** | Python, SQL, TypeScript, JavaScript, R, Bash |
| **Artificial intelligence** | Multi-agent systems, large language models, retrieval-augmented generation, semantic search, LangChain, Ollama, FAISS, ChromaDB |
| **Machine learning** | Statistical learning, ensemble methods, feature engineering, hyperparameter optimisation, probability calibration, model evaluation and explainability |
| **Systems architecture** | Event-driven architecture, asynchronous processing, distributed services, caching and performance engineering |
| **Quantitative computing** | Statistical inference, time-series forecasting, Monte Carlo simulation and mathematical optimisation |
| **Scientific computing** | NumPy, pandas, SciPy, statsmodels, scikit-learn, TensorFlow, XGBoost, Optuna |
| **Backend engineering** | FastAPI, Flask, REST APIs, database design |
| **Frontend engineering** | Next.js, React, TypeScript, Streamlit |
| **Data infrastructure** | PostgreSQL, Redis, SQLite, Redpanda, Kafka-compatible APIs |
| **MLOps** | MLflow, DVC, Evidently, model registries, experiment tracking and drift monitoring |
| **Cloud and infrastructure** | AWS EC2, S3, Elastic Beanstalk, Docker, Docker Compose |
| **Testing and automation** | pytest, GitHub Actions, CI/CD, n8n |

---

## Education

**MSc Data Science & Analytics**  
Brunel University London, United Kingdom

**BSc Actuarial Science**  
Curtin University, Australia

---

## Professional Certifications

| Certification | Issuing organisation | Year |
|:---|:---|:---:|
| **AI Engineer for Developers Associate** | DataCamp | 2026 |
| **Data Scientist: Machine Learning Specialist** | Codecademy | 2024 |
| **Google Advanced Data Analytics Professional Certificate** | Google | 2023 |

---

[Email](mailto:ijazkakkod@gmail.com) · [GitHub](https://github.com/IjazKakkodDS)
