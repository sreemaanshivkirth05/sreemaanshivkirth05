<div align="center">

# Sreemaan Shivkirth Venkatesh

### Software Engineer · AI Engineer · Data Engineer

I build backend systems, data platforms, and AI applications that make complex data useful, reliable, and traceable.

**Dallas, Texas · M.S. Computer Science, Southern Methodist University (2026)**

[LinkedIn](https://www.linkedin.com/in/sreemaan-venkatesh/) &nbsp;·&nbsp; [Email me](mailto:sreemaanvenkatesh@gmail.com) &nbsp;·&nbsp; [All repositories](https://github.com/sreemaanshivkirth05?tab=repositories)

[Projects](#selected-projects) &nbsp;·&nbsp; [Experience](#professional-experience) &nbsp;·&nbsp; [Skills](#technical-skills) &nbsp;·&nbsp; [Education](#education) &nbsp;·&nbsp; [Open source](#open-source)

</div>

---

## About

I'm a software engineer with a background in data analytics and automation. At Dynergic Group, I worked across operational systems, APIs, data reconciliation, and reporting for rental and fleet operations. I completed my master's in computer science at SMU in May 2026.

I enjoy building the parts of a system that make it dependable: clear API contracts, reproducible data pipelines, access controls, tests, and AI workflows with measurable evaluations and human oversight.

**Open to software engineering, applied AI, data engineering, and analytics opportunities.**

## Engineering in numbers

| Professional experience | AI evaluation | Data engineering |
| :--- | :--- | :--- |
| **5 operational areas** integrated through backend services | **80%** held-out score across 10 unseen simulated incident scenarios | **10,738** versioned SEC financial facts in CreditLake |
| **5+ hours/week** saved through reporting automation | **120** simulated pipelines managed by Pipeline Ops Agent | **187,873** source rows processed in the e-commerce lakehouse |

---

## Selected projects

### [Pipeline Ops Agent](https://github.com/sreemaanshivkirth05/pipeline-ops-agent)

**AI-powered incident triage, dependency tracing, and human-approved remediation.**

An agent identifies the root cause of failures across 120 simulated data pipelines, traces downstream impact, identifies affected consumers and owners, and proposes a recovery action. Execution requires approval enforced through the workflow and database.

| Development evaluation | Held-out evaluation | Real-world-data scenarios |
| :---: | :---: | :---: |
| **100%** (25 scenarios) | **80%** (10 scenarios) | **83.3%** (12 NYC TLC scenarios) |

The held-out failures are documented in the repository rather than hidden. Automated tests and evaluation gates run in CI.

`Python` · `LangGraph` · `MCP` · `A2A` · `PostgreSQL` · `Docker`

[Explore the code, evaluation and limitations](https://github.com/sreemaanshivkirth05/pipeline-ops-agent)

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/sreemaanshivkirth05/fincredit-ai"><img src="https://raw.githubusercontent.com/sreemaanshivkirth05/fincredit-ai/main/docs/screenshots/landing.png" alt="FinCredit AI landing page" width="100%"></a>
<h3><a href="https://github.com/sreemaanshivkirth05/fincredit-ai">FinCredit AI</a></h3>
<p>Full-stack financial research and paper-trading platform with market and SEC data, portfolios, evidence-backed AI analysis, audit records, and deterministic fallbacks.</p>
<p><code>Next.js</code> <code>TypeScript</code> <code>FastAPI</code> <code>PostgreSQL</code> <code>LangGraph</code></p>
<a href="https://github.com/sreemaanshivkirth05/fincredit-ai">Repository and screenshots</a>
</td>
<td width="50%" valign="top">
<a href="https://github.com/sreemaanshivkirth05/creditlake-financial-data-platform"><img src="https://raw.githubusercontent.com/sreemaanshivkirth05/creditlake-financial-data-platform/main/demo/dashboard-desktop.jpg" alt="CreditLake financial research dashboard" width="100%"></a>
<h3><a href="https://github.com/sreemaanshivkirth05/creditlake-financial-data-platform">CreditLake</a></h3>
<p>Point-in-time financial data warehouse over SEC filings. Preserves amended values and publishes only after quality checks pass. Validated with 23 dbt checks and 39 Python tests.</p>
<p><code>Python</code> <code>DuckDB</code> <code>dbt</code> <code>Airflow</code> <code>Parquet</code></p>
<a href="https://github.com/sreemaanshivkirth05/creditlake-financial-data-platform">Repository and architecture</a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/sreemaanshivkirth05/ai-data-engineer"><img src="https://raw.githubusercontent.com/sreemaanshivkirth05/ai-data-engineer/main/docs/images/cleaner-plan.png" alt="Data Quality Studio showing a proposed cleaning plan" width="100%"></a>
<h3><a href="https://github.com/sreemaanshivkirth05/ai-data-engineer">AI Data Engineer — Data Quality Studio</a></h3>
<p>Multi-agent platform for dataset profiling, approval-based cleaning, natural-language analytics, and pipeline architecture. Preserves original data and supports rollback. Presented at the 2026 SMU Industry Innovation Summit.</p>
<p><code>Python</code> <code>FastAPI</code> <code>pandas</code> <code>LLMs</code> <code>RAG</code></p>
<a href="https://github.com/sreemaanshivkirth05/ai-data-engineer">Repository and workflow</a>
</td>
<td width="50%" valign="top">
<a href="https://github.com/sreemaanshivkirth05/customer-segmentation-churn-ecommerce"><img src="https://raw.githubusercontent.com/sreemaanshivkirth05/customer-segmentation-churn-ecommerce/main/reports/figures/executive_summary.png" alt="Customer segmentation and churn executive summary" width="100%"></a>
<h3><a href="https://github.com/sreemaanshivkirth05/customer-segmentation-churn-ecommerce">Customer Segmentation &amp; Churn</a></h3>
<p>Analytics and machine learning pipeline over 1.07 million retail transaction lines, with leakage checks, 0.784 out-of-time ROC-AUC, and revenue-focused retention analysis.</p>
<p><code>PostgreSQL</code> <code>Python</code> <code>scikit-learn</code> <code>Power BI</code></p>
<a href="https://sreemaanshivkirth05.github.io/customer-segmentation-churn-ecommerce/">Live dashboard</a> · <a href="https://github.com/sreemaanshivkirth05/customer-segmentation-churn-ecommerce">Repository</a>
</td>
</tr>
</table>

### More engineering work

| Project | What I built |
| :--- | :--- |
| [E-Commerce Lakehouse Pipeline](https://github.com/sreemaanshivkirth05/ecommerce-lakehouse-pipeline) | Incremental Bronze/Silver/Gold ETL with Airflow, dbt, lineage, quarantine, idempotent backfills, and S3/Snowflake-compatible configurations. |
| [Agent Nexus AI](https://github.com/sreemaanshivkirth05/agent-nexus-ai) | In-development enterprise agent platform. Public v0.1.0 includes tenant-aware FastAPI services, authentication, PostgreSQL row-level security, and audit history. |
| [RainUSE Nexus](https://github.com/sreemaanshivkirth05/RainUSE-Nexus) | AI-assisted geospatial prospecting. |
| [F1 Predictor](https://github.com/sreemaanshivkirth05/f1-predictor) | Motorsport analytics and prediction. |

---

## Professional experience

### Dynergic Group — Software engineering & data analytics

*June 2023 – July 2024 · India*

- Built Python and FastAPI REST services connecting rental, billing, dispatch, customer and fleet systems; containerized services with Docker for AWS.
- Reconciled data from rental, CRM and GPS telematics systems into consistent reporting datasets with SQL.
- Partnered with operations and finance to establish KPI definitions and maintain reporting for utilization, revenue, invoicing, downtime and service activity.
- Automated recurring reporting and data preparation, reducing manual effort by at least five hours per week.

### Dynergic Group — Internship

*January 2023 – May 2023 · India*

- Developed reusable Python and SQL validation utilities and tested REST endpoints and database integrations.
- Resolved schema mismatches, duplicates, missing values and other data-quality issues across operational datasets.

## Technical skills

| Focus | Technologies |
| :--- | :--- |
| Software development | Python, TypeScript, JavaScript, Java, SQL, Bash, React, Next.js, FastAPI, REST, Node.js |
| Applied AI | OpenAI API, LangGraph, LangChain, RAG, MCP, tool calling, structured outputs, evaluation, human-in-the-loop |
| Data engineering | Apache Spark, Airflow, dbt, Kafka, ETL/ELT, Parquet, pandas, data modeling, schema validation |
| Databases & analytics | PostgreSQL, DuckDB, Snowflake, MySQL, Power BI, Excel, scikit-learn |
| Cloud & reliability | AWS, Docker, GitHub Actions, CI/CD, Linux, pytest, API testing, integration testing |

## Education

**Southern Methodist University — Lyle School of Engineering**  
Master of Science in Computer Science · Dallas, Texas · May 2026

**Sri Krishna Arts and Science College**  
Bachelor of Science in Computer Science · May 2023

**Certification:** IBM Artificial Intelligence Fundamentals · October 2025

## Open source

I work on real issues in open-source Python projects, investigate root causes, and write regression tests.

- [pins-python — PR #368](https://github.com/rstudio/pins-python/pull/368)
- [Open3D-ML — PR #701](https://github.com/isl-org/Open3D-ML/pull/701)

---

<div align="center">

### Let's connect

I'm interested in building dependable software, data systems, and applied AI products with teams solving practical problems.

[Connect on LinkedIn](https://www.linkedin.com/in/sreemaan-venkatesh/) &nbsp;·&nbsp; [Send an email](mailto:sreemaanvenkatesh@gmail.com)

</div>
