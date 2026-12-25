<div align="center">

<a href="https://readme-typing-svg.demolab.com">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=20&duration=2800&pause=700&color=39D98A&center=true&vCenter=true&width=850&lines=Turning+business+data+into+clear+decisions.;Building+predictive+systems+with+machine+learning.;Engineering+grounded+AI+applications.;Connecting+data%2C+models%2C+and+products." alt="Data and AI engineering introduction"/>
</a>

# Data & AI Solutions Engineer

**I connect business data, predictive models, and AI applications to build useful, reliable products.**

<br/>

<a href="https://www.linkedin.com/in/youssef-elzahar-620855186/"><img src="https://img.shields.io/badge/LINKEDIN-071321?style=for-the-badge&logo=linkedin&logoColor=25C6DA" alt="LinkedIn"/></a>
<a href="https://github.com/youssefelzahar"><img src="https://img.shields.io/badge/GITHUB-071321?style=for-the-badge&logo=github&logoColor=E6EDF3" alt="GitHub"/></a>
<a href="https://youssefelzahar.github.io/"><img src="https://img.shields.io/badge/PORTFOLIO-071321?style=for-the-badge&logo=githubpages&logoColor=39D98A" alt="Portfolio"/></a>
<a href="mailto:youssefalzahar12@gmail.com"><img src="https://img.shields.io/badge/EMAIL-071321?style=for-the-badge&logo=gmail&logoColor=F5A623" alt="Email"/></a>

<br/><br/>

<img src="https://img.shields.io/badge/DATA%20INTELLIGENCE-071321?style=for-the-badge&logo=powerbi&logoColor=25C6DA" alt="Data intelligence"/>
<img src="https://img.shields.io/badge/MACHINE%20LEARNING-071321?style=for-the-badge&logo=scikitlearn&logoColor=39D98A" alt="Machine learning"/>
<img src="https://img.shields.io/badge/AI%20APPLICATIONS-071321?style=for-the-badge&logo=openai&logoColor=25C6DA" alt="AI applications"/>
<img src="https://img.shields.io/badge/SYSTEMS%20ENGINEERING-071321?style=for-the-badge&logo=docker&logoColor=39D98A" alt="Systems engineering"/>

</div>

---

## `> what_i_build`

I work across the journey from operational data to intelligent products. My focus is not only on building models or dashboards, but on connecting the pieces into solutions that can be used, evaluated, and maintained.

<table>
<tr>
<td width="50%" valign="top">

### ◈ Business & Data Intelligence

- ERP data extraction and transformation
- SQL-based analysis and KPI reporting
- Power BI dashboards and business metrics
- Data profiling, quality checks, and exploration

</td>
<td width="50%" valign="top">

### ◈ Predictive Intelligence

- Exploratory data analysis and feature engineering
- Classification and forecasting
- Model evaluation and threshold selection
- Translating model outputs into business decisions

</td>
</tr>
<tr>
<td width="50%" valign="top">

### ◈ AI-Powered Applications

- Retrieval-Augmented Generation (RAG)
- LLM integration and structured outputs
- Embeddings, semantic search, and knowledge graphs
- Tool-connected and agent-oriented workflows

</td>
<td width="50%" valign="top">

### ◈ Backend & Systems Engineering

- FastAPI services and REST APIs
- Database design and integration
- Docker, asynchronous processing, and message queues
- Load testing, monitoring, and system reliability

</td>
</tr>
</table>

---

## `> engineering_approach`

I think about solutions as a connected lifecycle: establish trustworthy data, build the right intelligence for the problem, expose it through a usable product, and monitor how it behaves.

```mermaid
flowchart TB
    S["Business & Operational Data"] --> I["Ingestion & Validation"]
    I --> F[("Curated Data Foundation")]

    F --> BI["Analytics & BI"]
    F --> ML["Predictive Machine Learning"]
    F --> AI["RAG & AI Applications"]

    BI --> API["APIs & Product Interfaces"]
    ML --> API
    AI --> API

    API --> O["Monitoring & Evaluation"]
    O -. "feedback and improvement" .-> F
```

### Engineering principles

- **Evidence over assumptions:** analytical explanations should be traceable to data and computations.
- **Business-aware evaluation:** model thresholds and errors should be considered in terms of their operational cost.
- **Reliable delivery:** APIs, data pipelines, and models need testing, observability, and clear failure behavior.
- **Responsible claims:** distinguish measured results from simulations, assumptions, and future work.
- **End-to-end ownership:** connect data preparation, intelligence, backend services, and the user experience.

---

## `> featured_projects`

These projects represent three sides of the same goal: turning data into useful decisions and intelligent applications.

<table>
<tr>
<td width="50%" valign="top">

### ⚡ Real-Time Transaction Fraud Detection

A transaction risk-scoring system that combines ML predictions with business decision policies and operational infrastructure.

**What I built**
- XGBoost experiments with chronological validation and test splits
- Cost-aware threshold selection and an `approve / review / decline` decision engine
- FastAPI scoring service with server-side account balance lookup
- Six API instances behind an Nginx load balancer
- Kafka prediction events, monitoring, and data-drift checks
- Load, reliability, and failure testing

**Measured result**

The E7 experiment reduced test-set business cost by approximately **30% versus E5** on the PaySim simulation, with fewer false positives and missed fraud cases.

<sub>PaySim is a simulator. These metrics are not a claim of real-world production performance.</sub>

**Stack:** Python · XGBoost · FastAPI · Nginx · Kafka · SQL

[Explore repository →](https://github.com/youssefelzahar/Real-Time-Transaction-Fraud-Detection)

</td>
<td width="50%" valign="top">

### 🧠 Multi-Organization RAG Platform

A document intelligence application that lets multiple organizations query their own documents using natural language.

**What I built**
- Document ingestion, extraction, chunking, and indexing
- Semantic retrieval using ChromaDB
- LLM-powered responses with Ollama
- Organization-level data isolation and role-based access
- Knowledge graph generation from entities and relationships
- FastAPI backend and Flutter chat interface
- MCP-connected document and data services

**Core idea**

Combine semantic retrieval, structured knowledge, and organization-aware access boundaries to make document knowledge easier to query.

**Stack:** Python · FastAPI · Ollama · ChromaDB · MySQL · Flutter · MCP

[Explore repository →](https://github.com/youssefelzahar/multi-org-chatbot)

</td>
</tr>
<tr>
<td colspan="2" valign="top">

### 🔎 AI Root Cause Analysis Platform

An analytics platform that investigates KPI movements, identifies contributing segments, and creates evidence-backed explanations for business users.

**What I built**
- CSV ingestion, data profiling, and schema validation
- Out-of-core profiling for large CSV datasets using DuckDB
- KPI detection, definition, and SQL Server integration
- Contribution analysis, anomaly detection, and driver decomposition
- Persisted investigations with structured evidence and query traces
- AI analyst that plans analysis and explains grounded results
- FastAPI backend and Next.js frontend

**Engineering highlights**

- The analytical engine computes results deterministically; the AI layer works from the resulting evidence rather than inventing metrics.
- Findings include provenance through evidence records and query traces.
- The repository currently documents **678 tests** across its analysis, API, and AI layers.

**Stack:** Python · FastAPI · DuckDB · SQL Server · PostgreSQL · Ollama · Next.js

[Explore repository →](https://github.com/youssefelzahar/AI-Root-Cause-Analysis-Platform-BRD)

</td>
</tr>
</table>

---

## `> professional_experience`

| Role | Organization | Period |
|---|---|---|
| ERP & Data Analyst | 3Brothers · Cairo, Egypt | Nov 2025 – Present |
| Full Stack Data Scientist Intern | Fixed Solutions · Cairo, Egypt | Jul 2025 – Oct 2025 |
| Freelance Data Analyst | FreelanceYard | Apr 2025 – Present |
| Machine Learning for Data Analysis Intern | NTI – Digital Egypt Youth | Internship |

**Selected work**
- Extracting and analyzing ERP data from Infor LN and Odoo using SQL.
- Building Power BI dashboards and automating KPI reporting.
- Developing AI-agent workflows, machine learning solutions, and Flask/FastAPI services.
- Delivering business-focused analysis and reporting.

---

## `> technical_toolkit`

| Area | Tools & Technologies |
|---|---|
| Programming | Python, SQL, PHP |
| Data analysis & BI | Pandas, NumPy, Polars, Power BI, SSRS |
| Machine learning | Scikit-learn, XGBoost, LightGBM, CatBoost, Statsmodels |
| AI & RAG | Ollama, Hugging Face, embeddings, ChromaDB, LangChain, MCP |
| Backend & APIs | FastAPI, Flask, Laravel, REST APIs |
| Databases | PostgreSQL, MySQL, SQL Server, DuckDB |
| Frontend | Flutter, React, Next.js |
| Engineering & automation | Docker, Git, GitHub Actions, n8n |
| ERP | Infor LN, Odoo |

<div align="center">

<img src="https://skillicons.dev/icons?i=python,php,mysql,postgres,docker,fastapi,git,linux,react,flutter" alt="Core technology icons"/>

</div>

---

## `> current_focus`

- LLM evaluation, observability, and reliable AI application design
- Multi-agent orchestration and tool-using systems
- Causal inference and graph machine learning
- Microsoft Fabric and modern data engineering
- MLOps, model serving, and scalable ML systems

---

## `> education`

**B.Sc. in Computer Science**  
El Shorouk Academy · Class of 2022

---

## `> github_activity`

<div align="center">

<img height="165" src="https://github-readme-stats.vercel.app/api?username=youssefelzahar&show_icons=true&hide_border=true&bg_color=071321&title_color=39D98A&icon_color=25C6DA&text_color=E6EDF3" alt="GitHub statistics"/>
<img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=youssefelzahar&layout=compact&hide_border=true&bg_color=071321&title_color=39D98A&text_color=E6EDF3" alt="Most used languages"/>

</div>

---

<div align="center">

<img src="assets/pixel-mascot.gif" width="140" alt="Animated pixel-art mascot"/>

### Let's turn data into intelligence — and intelligence into products.

[LinkedIn](https://www.linkedin.com/in/youssef-elzahar-620855186/) ·
[Portfolio](https://youssefelzahar.github.io/) ·
[Repositories](https://github.com/youssefelzahar?tab=repositories) ·
[Email](mailto:youssefalzahar12@gmail.com)

</div>
