<h1 align="center">
  <img src="https://readme-typing-svg.herokuapp.com?font=Fira+Code&weight=600&size=30&pause=1000&color=2563EB&center=true&vCenter=true&width=900&lines=Youssef+Boughanmi;Junior+Machine+Learning+&+Data+Engineer;Building+Intelligent+Data+Systems;Scaling+AI+from+Code+to+Production" />
</h1>

<p align="center">
  <b>Junior Machine Learning & Data Engineer</b><br/>
  Tunis, Tunisia 🇹🇳
</p>

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=boughanmiyoussef&label=Profile+Views&color=2563EB&style=flat" />
</p>

<p align="center">
  <a href="https://boughanmiyoussef.github.io/">🌐 Portfolio</a> •
  <a href="https://linkedin.com/in/youssef-boughanmi-4990222a0">💼 LinkedIn</a> •
  <a href="mailto:yussefboughanmy@gmail.com">✉️ Email</a>
</p>

---

## 👋 About Me

I'm **Youssef Boughanmi**, a **Junior Machine Learning & Data Engineer** focused on building end-to-end AI systems, predictive modeling pipelines, and robust data architectures. My work bridges classical machine learning with practical data engineering—ensuring models are backed by clean pipelines, automated testing, and reproducible deployments.

### 🔍 What I Do
- **Data Engineering & Lakehouse Architecture**: Automated ETL pipelines, Airflow DAGs, DuckDB/DuckLake storage, dbt transformations, and Medallion Architecture.
- **Machine Learning & AI**: Time-series forecasting, anomaly detection, feature engineering, and model optimization.
- **Generative AI & LLMOps**: Local RAG applications, vector search (ChromaDB), and local LLM execution via Ollama.
- **DevOps & Containerization**: Dockerized workflows, CI/CD with GitHub Actions, and stream deployments.

---

## 🧠 Core Expertise

**Machine Learning & AI**
- Classical ML & Ensembles (Scikit-learn, XGBoost, Optuna)
- Time Series Analysis (forecasting, anomaly detection, `TimeSeriesSplit`)
- Generative AI & RAG (LangChain, ChromaDB, Ollama, local LLM optimization)
- Model Interpretability (SHAP, feature importance)

**Data Engineering & Architecture**
- ETL Pipeline Orchestration (Apache Airflow, Python)
- Lakehouse & Data Warehousing (DuckDB, DuckLake, dbt, Medallion Architecture: Bronze, Silver, Gold)
- SQL Server, T-SQL, Star Schema modeling, window functions (`ROW_NUMBER()`, `LEAD()`)
- Automated Data Validation & Testing (68 dbt tests, Pytest, snapshot time travel)

**Software Engineering & DevOps**
- Python, C, Bash, SQL, JavaScript
- Docker Containerization & Hardware Profile Simulation
- CI/CD Pipelines (GitHub Actions, Ruff)
- Interactive Dashboard Development (Streamlit, Plotly, Render)

---

## 🚀 Flagship Production Projects

### 🏞️ **RetailLakehouse — End-to-End Lakehouse Analytics Platform**
> *Local Bronze/Silver/Gold lakehouse with DuckLake time travel and dbt testing*
- Built a local, zero-cost lakehouse on the Olist Brazilian e-commerce dataset (~100K orders), loading 9 raw CSVs into Parquet and modeling a star schema (`fct_order_items`, `fct_orders`, and 4 dimensions) with dbt.
- Stored every layer in DuckLake (`data/lakehouse.ducklake` + Parquet snapshots) with read-only dashboard access and versioned time travel.
- Handled real-world data issues—deduplicating reviews on `(review_id, order_id)`, collapsing 1M+ geolocation rows to 19K zip prefixes, and preserving leading zeros.
- Verified with 68 dbt tests (including Silver-to-Gold reconciliation), 15 Pytest unit tests, and GitHub Actions CI on synthetic sample data; deployed an anonymized snapshot dashboard on Render ([retaillakehouse.onrender.com](https://retaillakehouse.onrender.com)).
**Tech:** Python, SQL, DuckDB, DuckLake, dbt, Streamlit, Plotly, Pytest, Ruff, GitHub Actions, Render

### 📊 **DataFlow — End-to-End Local Data Pipeline & Orchestration**
> *Automated ETL orchestration and analytical data warehousing*
- Built a containerized ETL pipeline using Apache Airflow to orchestrate synthetic transaction generation (via Faker) and OLAP transformations in DuckDB.
- Designed analytical queries and an interactive Streamlit application to explore warehouse data and business KPIs.
- Wrote automated tests with Pytest and configured a GitHub Actions CI workflow to validate transformations on each push.
**Tech:** Apache Airflow, DuckDB, Streamlit, Python, Docker, Pytest, GitHub Actions

### 🗄️ **MedallionDB — Data Warehouse & Automated ETL Pipeline**
> *Enterprise-grade data warehousing with multi-source integration*
- Architected a Medallion-style data warehouse (Bronze, Silver, Gold layers) in SQL Server consolidating multi-source CRM and ERP transactional data into a Star Schema.
- Engineered automated T-SQL ETL stored procedures featuring `TRY-CATCH` error handling, duration tracking, and dynamic logging.
- Executed advanced data cleansing and deduplication using window functions (`ROW_NUMBER()`), `LEAD()`, and custom standardization schemas.
- Containerized SQL Server and dataset volumes via Docker for reproducible analytical execution.
**Tech:** SQL Server, T-SQL, Docker, Medallion Architecture, Dimensional Modeling

### 🤖 **DocuMint — Local Document Q&A with RAG**
> *Privacy-focused Retrieval-Augmented Generation pipeline*
- Engineered an end-to-end RAG pipeline parsing and indexing over 1,500 text chunks for semantic search.
- Integrated high-dimensional vector similarity search using ChromaDB with localized LLM execution via Ollama (`phi3:mini`, `tinyllama`).
- Developed a responsive Streamlit web app with drag-and-drop PDF upload optimized for resource-constrained environments.
- Achieved sub-5-second query response times under 8GB RAM hardware limits.
**Tech:** Python, LangChain, ChromaDB, Ollama, Streamlit, RAG, NLP

### 👁️ **FastYolo — CPU-Only Object Detection for Edge Devices**
> *Real-time computer vision optimized for resource-constrained hardware*
- Implemented a CPU-optimized real-time object detection pipeline using YOLOv4-Tiny tailored for edge hardware like the Raspberry Pi 4B.
- Built a Docker-based edge hardware profile simulator to benchmark inference under strict memory and CPU thread constraints.
- Created an evaluation suite measuring FPS, latency, mAP, precision, and recall on COCO validation data.
- Containerized deployment dependencies via Docker for reproducible cross-platform execution via OpenCV's DNN module.
**Tech:** Python, OpenCV, YOLOv4-Tiny, Computer Vision, Docker

### 📈 **StockSentinel — Financial Anomaly Detection System**
> *Real-time market volatility monitoring and system resilience*
- Developed an unsupervised anomaly detector to identify financial market volatility spikes using Isolation Forest and Z-scores.
- Engineered streaming financial indicators including RSI, rolling volatility, and volume-based signals from financial APIs.
- Reduced data ingestion latency by 40% using caching, adding retry logic and local cache fallbacks for data outages.
- Deployed an interactive Streamlit dashboard on Render.
**Tech:** Python, Scikit-Learn, Pandas, Plotly, Streamlit, APIs, Render

### 🚲 **BikeDemand — Temporal Demand Forecasting Platform**
> *Rigorous time-series forecasting with zero data leakage*
- Designed an automated forecasting system to predict hourly bike-sharing demand using historical usage logs.
- Engineered cyclical temporal features (sine/cosine transformations) and lag variables to capture multi-scale seasonality.
- Applied `TimeSeriesSplit` cross-validation to prevent data leakage and tuned hyperparameters using Optuna.
- Achieved an $R^2$ of 0.9162 and RMSE of 63.62, evaluating feature importance via SHAP.
**Tech:** Python, Scikit-Learn, Optuna, SHAP, Time Series Analysis

---

## 🛠️ Technology Stack

### Programming & Core
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=postgresql&logoColor=white)
![C](https://img.shields.io/badge/C-00599C?style=for-the-badge&logo=c&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=for-the-badge&logo=gnu-bash&logoColor=white)

### Data Engineering & Warehousing
![Apache Airflow](https://img.shields.io/badge/Apache_Airflow-017CEE?style=for-the-badge&logo=apache-airflow&logoColor=white)
![DuckDB](https://img.shields.io/badge/DuckDB-FFF000?style=for-the-badge&logo=duckdb&logoColor=black)
![DuckLake](https://img.shields.io/badge/DuckLake-0D9488?style=for-the-badge&logo=data&logoColor=white)
![dbt](https://img.shields.io/badge/dbt-FF694B?style=for-the-badge&logo=dbt&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL_Server-CC2927?style=for-the-badge&logo=microsoft-sql-server&logoColor=white)
![ETL](https://img.shields.io/badge/ETL-4B8BBE?style=for-the-badge&logo=data&logoColor=white)

### Machine Learning & GenAI
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-FF6F00?style=for-the-badge&logo=xgboost&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white)

### DevOps & Tools
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=github-actions&logoColor=white)
![Pytest](https://img.shields.io/badge/Pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white)
![Ruff](https://img.shields.io/badge/Ruff-D7FF64?style=for-the-badge&logo=ruff&logoColor=black)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)

---

## 🎓 Education

**Holberton School — Tunis, Tunisia**  
*Full-Stack Software Engineering – Machine Learning Specialization*  
**Graduation: May 2026**

**Core Coursework:**
- Data Engineering & Automated ETL Pipelines
- Database Architecture & T-SQL Warehousing
- Advanced Machine Learning & Model Optimization
- Deep Learning & Neural Networks
- DevOps, Containerization, & CI/CD Workflows

---

## 📈 GitHub Statistics

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=boughanmiyoussef&show_icons=true&theme=dark&hide_border=true&bg_color=0D1117" />
</p>

<p align="center">
  <img src="https://github-readme-streak-stats.herokuapp.com/?user=boughanmiyoussef&theme=dark&hide_border=true&background=0D1117" />
</p>

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=boughanmiyoussef&layout=compact&theme=dark&hide_border=true&bg_color=0D1117" />
</p>

---

## 💡 Engineering Philosophy

> *"Engineering is not just about making things work — it's about making them reliable, scalable, and meaningful."*

I believe in:
- **Clean Code**: Writing maintainable, documented, and tested code (`pytest`, `ruff`, CI/CD).
- **Robust Architecture**: Building resilient data pipelines and clean database schemas.
- **Practical AI**: Delivering solutions optimized for real-world constraints and hardware limits.
- **Continuous Growth**: Constantly refining systems for performance and scalability.

---

## 📬 Get in Touch

I'm actively looking for **Junior Machine Learning & Data Engineering** roles and exciting technical collaborations!

<p align="center">
  <a href="https://linkedin.com/in/youssef-boughanmi-4990222a0">
    <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" />
  </a>
  <a href="mailto:yussefboughanmy@gmail.com">
    <img src="https://img.shields.io/badge/Gmail-EA4335?style=for-the-badge&logo=gmail&logoColor=white" />
  </a>
  <a href="https://github.com/boughanmiyoussef">
    <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" />
  </a>
  <a href="https://boughanmiyoussef.github.io/">
    <img src="https://img.shields.io/badge/Portfolio-2563EB?style=for-the-badge&logo=vercel&logoColor=white" />
  </a>
</p>

---

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=2563EB&height=90&section=footer" />
</p>

<div align="center">
  <i>⭐️ Built with precision by <a href="https://github.com/boughanmiyoussef">Youssef Boughanmi</a></i>
</div>
