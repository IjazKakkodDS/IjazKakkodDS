![Ijaz Kakkod | AI/ML Systems Engineer](assets/ijaz-systems.svg)

I specialise in **Artificial Intelligence, Machine Learning and Systems Architecture**. My work covers multi-agent systems, generative AI, predictive modelling, distributed computing and machine learning infrastructure.

I design and build software across the AI/ML lifecycle, from mathematical modelling and algorithm development to inference services, event-driven applications, model monitoring and deployment. My principal engineering interests are computational efficiency, system reliability, model interpretability and the design of software that scales.

I have **7+ years of professional experience** across actuarial analysis, technology, quantitative modelling and data analytics. My academic background combines a **BSc in Actuarial Science** with an **MSc in Data Science & Analytics**.

[AgentX](https://github.com/IjazKakkodDS/agentx-risk-validation-system) · [Fraud Intelligence](https://github.com/IjazKakkodDS/transaction-fraud-intelligence-console) · [AutoML](https://github.com/IjazKakkodDS/ai-automl-app) · [Explainable AI](https://github.com/IjazKakkodDS/insurance-claim-severity-xai-system) · [Contact](mailto:ijazkakkod@gmail.com)

---

## Technical Expertise

| Discipline | Specialisation |
|:---|:---|
| **Artificial Intelligence** | Generative AI, large language models, multi-agent orchestration, retrieval-augmented generation, semantic search and vector embeddings |
| **Machine Learning** | Predictive modelling, ensemble methods, feature engineering, hyperparameter optimisation and explainable AI |
| **Systems Architecture** | Distributed services, event-driven architecture, asynchronous processing, caching and performance engineering |
| **MLOps** | Experiment tracking, model registries, data versioning, drift detection, automated testing and deployment |
| **Software Engineering** | Backend development, API design, database architecture, full-stack applications and workflow automation |
| **Quantitative Modelling** | Statistical inference, time-series forecasting, simulation, financial modelling and actuarial mathematics |

---

## Selected Engineering Projects

### 01. AgentX

**Multi-Agent AI | Automated Model Validation | Model Governance**

AgentX is a model validation system built around seven specialist agents. Each agent is responsible for a defined part of the validation process, including data quality, statistical assessment, predictive performance, explainability, distributional drift and compliance review.

The system combines quantitative validation with retrieval-augmented analysis. Historical findings are indexed for semantic retrieval, allowing subsequent evaluations to reference previous results and identify changes in model behaviour.

Each validation run produces a structured dossier containing the underlying evidence, individual agent findings and consolidated recommendations. Model approval remains an independent human decision.

| Specialist Agents | Evidence Artefacts | Fast Suite Tests Passed | Median Validation Time |
|:---:|:---:|:---:|:---:|
| **7** | **8/8** | **268** | **2.43 s** |

**Technology**

`Python` `FAISS` `LLMs` `scikit-learn` `SHAP` `pytest`

[Repository & Technical Documentation](https://github.com/IjazKakkodDS/agentx-risk-validation-system)

---

### 02. Transaction Fraud Intelligence Console

**Distributed Systems | Machine Learning | Transaction Processing**

A full-stack fraud investigation platform combining machine learning, rule-based scoring, behavioural analysis and graph-based risk signals.

The architecture separates portfolio scoring from case investigation. Transactions are processed asynchronously, allowing analysts to investigate individual cases while larger scoring workloads continue in the background.

The investigation workflow includes feature attribution, AI-generated case summaries, analyst verdicts and an audit history. Indexed database queries and streaming exports support the retrieval and extraction of large result sets.

#### Performance Benchmarks

| Transactions | Scoring Throughput | Page 1,000 Latency | Streaming Export |
|:---:|:---:|:---:|:---:|
| **10,000,000** | **~1,610 tx/s** | **379 ms** | **1.64 GiB** |

The benchmark used a controlled synthetic transaction portfolio. The API completed the export without restarting.

**Technology**

`Python` `FastAPI` `PostgreSQL` `Redis` `Redpanda` `Next.js` `TypeScript` `Docker` `n8n`

[Repository](https://github.com/IjazKakkodDS/transaction-fraud-intelligence-console) · [Interactive Demo](https://transaction-fraud-intelligence-cons.vercel.app) · [Benchmark Methodology](https://github.com/IjazKakkodDS/transaction-fraud-intelligence-console/blob/master/docs/RISK_SCAN_BENCHMARKS.md)

---

### 03. AutoML Intelligence Platform

**Automated Machine Learning | Generative AI | Retrieval-Augmented Generation**

An automated machine learning platform covering data preparation, exploratory analysis, feature engineering, model training, comparative evaluation, forecasting and AI-assisted reporting.

The platform consists of eight independently executable workflow modules exposed through a FastAPI backend. Intermediate datasets and model outputs can be inspected at each stage, allowing individual experiments to be repeated without rerunning the entire pipeline.

The generative AI component combines sentence embeddings, FAISS vector search and local language model inference. Retrieved documents provide context for analytical summaries and follow-up queries.

#### Performance Benchmarks

| Workflow Modules | Tests Passed | Preprocessing P50 | Logistic Regression Training P50 |
|:---:|:---:|:---:|:---:|
| **8** | **57** | **231 ms** | **818 ms** |

Execution times were measured locally using the Telco Customer Churn dataset.

**Technology**

`Python` `FastAPI` `FAISS` `Ollama` `Sentence Transformers` `scikit-learn` `Next.js` `Docker`

[Repository](https://github.com/IjazKakkodDS/ai-automl-app) · [Application Walkthrough](https://github.com/IjazKakkodDS/ai-automl-app/blob/main/docs/evidence/visual_evidence_inventory.md)

---

### 04. Explainable Insurance Claim Severity

**Applied Machine Learning | Explainable AI | MLOps**

A machine learning system for estimating insurance claim severity using the Allstate Claims Severity dataset.

Five candidate models were evaluated across 188,318 observations and 132 predictive features. XGBoost was selected for inference, with SHAP providing both global feature importance and individual prediction explanations.

The application supports scenario analysis, allowing users to examine how changes in individual features affect predicted claim severity.

Training, inference and monitoring are maintained as separate workflows. The model lifecycle includes experiment tracking, dataset versioning, model registration, drift assessment and controlled promotion and rollback.

#### Model Evaluation

| Training Records | Features | Candidate Models |
|:---:|:---:|:---:|
| **188,318** | **132** | **5** |

| Selected Model | MAE | RMSE | R² |
|:---:|:---:|:---:|:---:|
| **XGBoost** | **1,190.07** | **1,864.94** | **0.5738** |

**Technology**

`Python` `XGBoost` `SHAP` `MLflow` `DVC` `Evidently` `FastAPI` `Next.js` `Docker`

[Repository](https://github.com/IjazKakkodDS/insurance-claim-severity-xai-system) · [Interactive Demo](https://insurance-claim-severity-xai-system.vercel.app/) · [Engineering Case Study](https://github.com/IjazKakkodDS/insurance-claim-severity-xai-system/blob/main/docs/PORTFOLIO_CASE_STUDY.md)

---

## Technology Stack

| Area | Technologies |
|:---|:---|
| **Languages** | Python, SQL, TypeScript, JavaScript, R, Bash |
| **AI & Retrieval** | LangChain, Ollama, FAISS, ChromaDB, Sentence Transformers |
| **Machine Learning** | scikit-learn, XGBoost, TensorFlow, Optuna, SHAP, LIME |
| **Scientific Computing** | NumPy, pandas, SciPy, statsmodels |
| **Backend** | FastAPI, Flask, REST APIs, asynchronous programming |
| **Frontend** | Next.js, React, TypeScript, Streamlit |
| **Databases & Messaging** | PostgreSQL, Redis, SQLite, Redpanda, Kafka-compatible APIs |
| **MLOps** | MLflow, DVC, Evidently, experiment tracking and model monitoring |
| **Infrastructure** | Docker, Docker Compose, GitHub Actions, AWS EC2, S3, Elastic Beanstalk |
| **Automation** | n8n, CI/CD, automated testing |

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

## Engineering Interests

- Multi-agent systems and autonomous reasoning
- Machine learning infrastructure and scalable inference
- Distributed computing and high-throughput data processing
- Model evaluation, interpretability and reliability
- Quantitative computing and mathematical optimisation

---

[Email](mailto:ijazkakkod@gmail.com) · [GitHub](https://github.com/IjazKakkodDS)
