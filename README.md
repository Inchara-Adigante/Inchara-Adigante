<h1 align="center">Hi, I'm Inchara Adigante 👋</h1>

<p align="center">
  <b>Data Engineer</b> · MS Information Systems, Northeastern University (Dec 2026) · Boston, MA (open to relocation)
</p>

<p align="center">
  <a href="https://linkedin.com/in/incharaadigante"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:adiganteinchara@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=flat&logo=gmail&logoColor=white" alt="Email"></a>
  <a href="https://adiganteinchara.vercel.app/"><img src="https://img.shields.io/badge/Portfolio-000000?style=flat&logo=vercel&logoColor=white" alt="Portfolio"></a>
  <a href="https://github.com/Inchara-Adigante"><img src="https://img.shields.io/badge/GitHub-181717?style=flat&logo=github&logoColor=white" alt="GitHub"></a>
  <img src="https://img.shields.io/badge/AWS%20Certified-Data%20Engineer%20Associate-FF9900?style=flat&logo=amazonwebservices&logoColor=white" alt="AWS Certified Data Engineer – Associate">
</p>

---

### About me

I'm a data engineer who builds platforms end to end: from raw, messy source data to trusted warehouse tables, then to the dashboards, models and AI assistants that people use to make decisions. I care about the unglamorous parts that make data reliable: incremental loads that match a full rebuild, quality gates that stop bad data before it's published, and pipelines that are safe to re-run.

- 🏗️ **Data engineering:** PySpark batch and Structured Streaming, data lakes on S3, star schemas with SCD Type 2, incremental loads and backfills, Airflow orchestration
- ✅ **Data quality & reliability:** write-audit-publish, automated quality checks, exactly-once streaming sinks, monitoring and runbooks
- 🤖 **ML & AI:** TensorFlow, scikit-learn, reliability analysis, LLM agents with tool use and grounded, cited answers
- ☁️ **Cloud & DevOps:** AWS Certified Data Engineer – Associate (S3, Glue, Redshift, Athena), Snowflake, GCP, Azure, Terraform, Docker, CI/CD with GitHub Actions
- 📊 **Analytics:** SQL, DuckDB, Power BI (DAX), Streamlit, Splunk
- 📫 Open to **Data Engineer, Analytics Engineer and ML Engineer** roles

---

### Experience

| Role | Highlights |
|---|---|
| **Data Engineer Co-op**, Skyworks Solutions · Jun–Dec 2025 | Cut a recurring report from **3+ hours to under 10 minutes**; automated data checks that removed **15+ hours** of manual review a week at 99% accuracy |
| **Packaged App Development Associate**, Accenture · Nov 2023–Jul 2024 | Made **15+ scheduled ETL workflows 45% faster** (Python, PySpark, SQL, Snowflake); added 20+ Snowflake data-quality checks |
| **Data Engineering Intern**, Bharat Electronics · Jun–Dec 2022 | Standardized **12,000+ radar module test records** and built Power BI dashboards to spot recurring batch failures |

---

### Featured projects

#### 🛒 [ShopSense AI: Retail Intelligence and Real-Time Data Platform](https://github.com/Inchara-Adigante/Shopsense-AI)
A retail data platform that predicts which products will run out of stock, explains what is driving their demand, and recommends what to reorder. It runs from simulated retail data through an S3-style lake, PySpark and a star-schema warehouse, to a dashboard and an AI assistant.
- Incremental pipeline with 67 quality checks that gives **the same result as a full rebuild** across all 10 warehouse tables
- Real-time Spark Streaming with **0 events lost or double-counted**, even after killing the job mid-stream
- AI assistant that answers from the warehouse and **cites the rows behind every number**

`PySpark` `Spark Streaming` `SQL` `DuckDB` `Airflow` `AWS` `Terraform` `Streamlit` `Claude API`

#### 🤖 [RoboFlow: Warehouse Robot Fleet Simulator](https://github.com/Inchara-Adigante/RoboFlow)
*In progress (4 of 5 stages done).* Ten autonomous robots carry inventory across a 50 × 50 warehouse, planning their routes with A\* and avoiding racks, obstacles and each other, coordinated by a backend with a REST API, a Redis task queue and PostgreSQL.
- Space-time A\* with a reservation table: **collision-free every tick**, deadlocks broken by a robot stepping aside, each task to the nearest free robot
- REST API that took 100 concurrent task requests at **~405 requests/s with 0 errors**, every task stored and queued exactly once
- Failure recovery for breakdowns, dead batteries and blocked aisles: in a live run, **200 of 200 tasks finished, 0 lost, 0 done twice**, and a failed robot's task was picked up again in a median 0.11 s

`Python` `A* search` `FastAPI` `Redis` `PostgreSQL` `Docker` `pytest` `GitHub Actions`

#### 🌉 [OoruBridge: Bengaluru-to-US Marketplace](https://github.com/Inchara-Adigante/OoruBridge)
A marketplace that brings Bengaluru's neighbourhood shops to customers in San Jose and Denver, in English or Kannada, with one all-in price in dollars: items, air shipping, estimated import duty and fees.
- Checkout that **can't oversell** and never creates two orders on a retry (idempotency keys, tested with concurrent checkouts and restocks)
- Signed, once-only payment webhooks and tracking that a **database trigger** moves forward one step at a time, from the shop through US customs to the door
- Seller tools with hashed API keys, multi-shop packing and **INR payouts**, plus insights on a simulated year of orders (sweets sell **3.4×** before Deepavali)

`Python` `FastAPI` `PostgreSQL` `PL/pgSQL` `SQL` `HTML/CSS/JS` `pytest` `GitHub Actions`

#### 🎟️ [Event Management Database](https://github.com/Inchara-Adigante/Event-management-DB)
A PostgreSQL database for an event ticketing platform (venues, events and agendas, ticket tiers, orders, refunds, waitlists and door check-ins) that enforces its own business rules with constraints, triggers and transactional functions.
- Checkout that **never oversells**: 40 concurrent buyers for 25 seats gives exactly 25 tickets, every run
- No double-booked rooms (exclusion constraints), a ticket that gets in only once, and **row-level security** per organizer
- ~2 million rows of realistic data, 47 automated tests, 18 analytics questions in SQL, and indexes measured up to **4,400× faster**

`PostgreSQL` `PL/pgSQL` `SQL` `Python` `pytest` `GitHub Actions`

#### ⚡ [EV Reliability Intelligence & Failure Prediction Platform](https://github.com/Inchara-Adigante/ev-reliability-platform)
An end-to-end reliability analytics platform for a simulated fleet of 2,000 EVs. It runs from data generation through validation, a SQL Server warehouse, Weibull reliability analysis and a TensorFlow model that predicts component failures in the next 90 days.
- Validation and transformation pipeline that rejects bad records with reasons and logs every load to a `pipeline_log` table
- Censored Weibull fits that classify each component as infant mortality, random or wear-out
- Failure-risk model whose **High-risk tier holds 4.6% of components but catches 34% of failures (7.5× lift)**
- Power BI DAX measures and Splunk alerts for pipeline health, data quality and new high-risk parts

`Python` `SQL Server` `TensorFlow` `scikit-learn` `SciPy` `Power BI (DAX)` `Splunk` `Docker`

#### 🎯 [Jobzilla AI: AI-Powered Job Application Intelligence](https://github.com/Inchara-Adigante/JobzillaAI)
*Team project (3 people).* An application where AI agents debate how well your profile fits a job, then tailor your resume and cover letter. It uses semantic job matching, LangGraph multi-agent orchestration, MCP servers for GitHub and job-market context, and scheduled Airflow pipelines, deployed with CI/CD on GCP Cloud Run.

`Python` `LangGraph` `FastAPI` `Streamlit` `Pinecone` `PostgreSQL` `Airflow` `GCP`

### 📚 Learning in public

System design and data engineering explained simply, with diagrams and simulations, in [Lets-Learn](https://github.com/Inchara-Adigante/Lets-Learn):
- [How a video gets millions of likes](https://github.com/Inchara-Adigante/Lets-Learn/blob/main/system-design/how-like-counts-work.md): hot keys, sharded counters, batching (with an [interactive simulation](https://github.com/Inchara-Adigante/Lets-Learn/tree/main/system-design/likes-simulation))
- [How ticket sites stop two people booking the same seat](https://github.com/Inchara-Adigante/Lets-Learn/blob/main/system-design/how-seat-booking-works.md): race conditions, row locks, constraints, seat holds

---

### Tech stack

**Languages:** ![Python](https://img.shields.io/badge/Python-3670A0?style=flat&logo=python&logoColor=ffdd54) ![SQL](https://img.shields.io/badge/SQL-CC2927?style=flat&logo=microsoftsqlserver&logoColor=white) ![Go](https://img.shields.io/badge/Go-00ADD8?style=flat&logo=go&logoColor=white) ![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)

**Data & ML:** ![Apache Spark](https://img.shields.io/badge/Apache%20Spark-E25A1C?style=flat&logo=apachespark&logoColor=white) ![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat&logo=pandas&logoColor=white) ![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat&logo=numpy&logoColor=white) ![SciPy](https://img.shields.io/badge/SciPy-0C55A5?style=flat&logo=scipy&logoColor=white) ![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat&logo=scikit-learn&logoColor=white) ![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat&logo=tensorflow&logoColor=white) ![MLflow](https://img.shields.io/badge/MLflow-0194E2?style=flat&logo=mlflow&logoColor=white) ![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=flat)

**Databases:** ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white) ![SQL Server](https://img.shields.io/badge/SQL%20Server-CC2927?style=flat&logo=microsoftsqlserver&logoColor=white) ![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat&logo=mysql&logoColor=white) ![Snowflake](https://img.shields.io/badge/Snowflake-29B5E8?style=flat&logo=snowflake&logoColor=white) ![Cassandra](https://img.shields.io/badge/Cassandra-1287B1?style=flat&logo=apachecassandra&logoColor=white) ![DuckDB](https://img.shields.io/badge/DuckDB-FFF000?style=flat&logo=duckdb&logoColor=black) ![Amazon Redshift](https://img.shields.io/badge/Redshift-8C4FFF?style=flat&logo=amazonredshift&logoColor=white)

**Pipelines & DevOps:** ![Airflow](https://img.shields.io/badge/Airflow-017CEE?style=flat&logo=apacheairflow&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white) ![Terraform](https://img.shields.io/badge/Terraform-844FBA?style=flat&logo=terraform&logoColor=white) ![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=flat&logo=jenkins&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat&logo=githubactions&logoColor=white) ![Selenium](https://img.shields.io/badge/Selenium-43B02A?style=flat&logo=selenium&logoColor=white)

**Cloud:** ![GCP](https://img.shields.io/badge/Google%20Cloud-4285F4?style=flat&logo=googlecloud&logoColor=white) ![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat&logo=amazonwebservices&logoColor=white) ![Azure](https://img.shields.io/badge/Azure-0078D4?style=flat&logo=microsoftazure&logoColor=white) ![Netlify](https://img.shields.io/badge/Netlify-00C7B7?style=flat&logo=netlify&logoColor=white)

**Analytics & Monitoring:** ![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=flat&logo=powerbi&logoColor=black) ![Splunk](https://img.shields.io/badge/Splunk-000000?style=flat&logo=splunk&logoColor=white) ![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat&logo=streamlit&logoColor=white)

---

### GitHub activity

<p align="center">
  <img src="assets/stats.svg" alt="GitHub activity: contributions, streaks, pull requests, repositories and stars">
</p>
<p align="center">
  <img src="assets/languages.svg" alt="Top languages across public repositories">
</p>

<sub>Generated daily from GitHub's API by <a href="scripts/github_stats.py">scripts/github_stats.py</a>.</sub>
