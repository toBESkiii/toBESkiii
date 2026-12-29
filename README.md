<h1 align="center">Hi, I'm Oluwatobi Olatunji 👋</h1>

<p align="center">
  <strong>Applied AI · Agentic AI · Machine learning · Data engineering</strong><br>
  MSc Artificial Intelligence with Industrial Placement · University of East London
</p>

<p align="center">
  <a href="https://enterprise-document-intelligence-hpuelukdub93lz7xdquyc3.streamlit.app/"><img src="https://img.shields.io/badge/Live_demo-Document_Q%26A_app-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white" alt="Live demo: document Q&A app"></a>
  <a href="https://www.linkedin.com/in/olatunji-oluwatobi-samuel-1029532b1"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge" alt="Connect on LinkedIn"></a>
</p>

I build AI systems that turn raw data into decisions people can check. My recent work includes LLM agents that triage network intrusion alerts, a RAG app that answers questions from company reports with page citations, and machine learning models that flag customers likely to leave. I care most about proving a system works: tracing every answer to its source, testing against held-out data, and reporting results plainly, including where a model falls short.

## Featured projects

### NIDS: Agentic AI for Network Intrusion Triage

A multi-agent system that turns suspicious network traffic into investigation tickets mapped to **MITRE ATT&CK** techniques.

- A machine learning detector, trained on the **UNSW-NB15** dataset (real network traffic with simulated attacks), flags suspicious connections
- Five LLM agents (Triage, Analyst, Validator, Response and Execution) each handle one step of the investigation
- The agents are connected through n8n workflows running locally in Docker, using a free hosted LLM

`Python` `n8n` `Docker` `LLM agents` `UNSW-NB15` `MITRE ATT&CK`

### [Enterprise Document Intelligence](https://github.com/toBESkiii/enterprise-document-intelligence)

A retrieval-augmented generation (RAG) app that answers questions across **874 pages from 10 Unilever reports and policies**.

- Combines keyword search (BM25) with semantic search (pgvector), merged using Reciprocal Rank Fusion
- Every answer shows the passages and page numbers it used, and the app says so when the documents don't hold enough evidence
- Hosted on Streamlit Community Cloud with a Neon PostgreSQL database

**[Try the demo](https://enterprise-document-intelligence-hpuelukdub93lz7xdquyc3.streamlit.app/)**: ask *"What does Unilever say about supplier audits?"* and check the cited pages against the answer.

`Python` `PostgreSQL` `pgvector` `BM25` `Groq` `Streamlit`

### [SaaS Customer Health & Churn Prediction](https://github.com/toBESkiii/-saas-customer-churn-prediction)

A churn model built on **500 synthetic SaaS accounts**, joined from five tables.

- Compared logistic regression, random forest and XGBoost; the selected model caught **59.1% of customers who churned** (recall) on a held-out test set
- Tracked experiments in MLflow and served predictions through a tested FastAPI service packaged with Docker
- Built a dashboard for account health, with tests running in GitHub Actions

`Python` `SQL` `scikit-learn` `XGBoost` `MLflow` `FastAPI` `Docker` `GitHub Actions`

## More projects

| Project | What I worked on |
| --- | --- |
| [arXiv paper classifier](https://github.com/toBESkiii/arxiv-paper-classifier) | Built the text preprocessing and TF-IDF stages of a group PySpark pipeline that classified 1,000 abstracts across five research topics. |
| [Airline delay analytics](https://github.com/toBESkiii/airline-delay-analytics-pyspark) | Used PySpark to compare flight delays across airlines, airports and seasons. |
| [Chest X-ray classification](https://github.com/toBESkiii/covid19-xray-classification) | Compared a custom CNN with ResNet-50 and EfficientNet for four-class image classification in MATLAB. |

## Recent MSc coursework

- **Property sales in England and Wales**: compared postcode validation rules in a group project covering 9.1 million sales. We kept records with unusable postcodes for analyses that didn't need a location.

## Tools I use

<p>
  <img src="https://skillicons.dev/icons?i=python,postgres,sklearn,fastapi,docker,azure,git,githubactions&perline=8" alt="Python, PostgreSQL, scikit-learn, FastAPI, Docker, Azure, Git and GitHub Actions">
</p>

I use **Python and SQL** for analysis, **PySpark** for larger datasets, and **Docker, pytest and GitHub Actions** to package and test my work.

---

**Education** · MSc Artificial Intelligence with Industrial Placement, University of East London (2026–present) · BEng Computer Engineering, Redeemer's University (2025)
