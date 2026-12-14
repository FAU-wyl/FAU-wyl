<h1 align="center">Hi 👋, I'm Yulong</h1>

<p align="center">
  AI Engineer · Backend Developer · Big Data Engineer
</p>

<p align="center">
  Focused on AI Agents, MCP, Big Data Systems and Backend Engineering
</p>

---

## 🙋 About Me

- 🎓 M.Sc. in Data Science, FAU Erlangen-Nürnberg, Germany
- 🎓 B.Sc. in Data Science and Big Data Technology, China University of Mining and Technology(CUMT)
- 💻 Experienced in backend development, big data platforms and AI applications
- 🤖 Interested in LLM Agents, RAG, Tool Calling, MCP, big data and real-time systems
- ⚙️ Experienced with large-scale data pipelines, distributed computing and system optimization
- 🌱 Currently exploring event-driven AI agents and production-ready AI engineering

---

## 🧰 Tech Stack

### Programming Languages

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=databricks&logoColor=white)

### Big Data & Backend

![Hadoop](https://img.shields.io/badge/Hadoop-66CCFF?style=flat-square&logo=apachehadoop&logoColor=black)
![Spark](https://img.shields.io/badge/Apache%20Spark-E25A1C?style=flat-square&logo=apachespark&logoColor=white)
![Flink](https://img.shields.io/badge/Apache%20Flink-E6526F?style=flat-square&logo=apacheflink&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![Doris](https://img.shields.io/badge/Apache%20Doris-7B61FF?style=flat-square&logoColor=white)

### AI Engineering

![RAG](https://img.shields.io/badge/RAG-412991?style=flat-square)
![MCP](https://img.shields.io/badge/MCP-000000?style=flat-square)
![Ollama](https://img.shields.io/badge/Ollama-000000?style=flat-square)

---

## 🚀 Featured Projects

### 🛒 Real-Time Event-Driven E-Commerce Review Analysis Agent

[![Repository](https://img.shields.io/badge/GitHub-Repository-black?style=flat-square&logo=github)](https://github.com/FAU-wyl/flink-reviews-analysis-agent)

A real-time e-commerce review classification and sentiment analysis agent built with **Apache Flink Agents (0.3+)** and **MySQL Binlog**.

- Subscribes to MySQL 8.0 binlog (`ROW` / `FULL` metadata) with commit-ordered delivery and atomic local transaction checkpoints
- Dynamically enriches reviews via MySQL dimension tables (`products` for product context and `category_labels` for active topic taxonomy)
- Designed a two-stage routing workflow: Fast screening → conditional Deep review for low-confidence, sarcastic, multi-aspect, or high-risk reviews
- Integrated Flink Agents local Skills (`comment-sarcasm`, `comment-aspects`, `comment-complaint-risk`) dynamically loaded via `load_skill`
- Implemented sensory memory for cross-action orchestration and user/SKU short-term memory for recent review context across events
- Runs locally with Ollama models and pure config-file management, syncing final labels back to MySQL via primary-key upsert/delete

**Tech:** Python · Apache Flink Agents · MySQL Binlog · Ollama · Docker

---

### 🎮 Batch Grant Entitlements — Electronic Arts

A full-stack and AI engineering project for batch self-service authorization of EA game entitlements.

- Owned the development of a one-stop web-based batch authorization system
- Supported file upload, visual workflows and automated reports
- Replaced multi-team ticket-based processes and manual scripts
- Designed a layered backend architecture:
  `Routes → Controllers → Services → Clients`
- Built an asynchronous Worker Pool model for 100K-level ID batch processing
- Added concurrency protection with a maximum of 100 concurrent requests
- Used pessimistic and optimistic locking to maintain data consistency
- Exposed seven REST APIs as MCP Tools, Resources and Prompts
- Added confirmation annotations for sensitive tools
- Provided streaming communication through Streamable HTTP

**Tech:** TypeScript · React · Java · Spring Boot · MCP

---

### 📊 Business Target Forecasting and Management Platform - MeiTuan

A web-based platform that productized a previously manual Excel-based forecasting workflow.

- Built parameter management and result versioning with Spring Boot and MySQL
- Supported parameter comparison, rollback and historical traceability
- Migrated standalone Excel algorithms to PySpark on a distributed cluster
- Automated the workflow:
  `Parameter Configuration → Algorithm Execution → Result Persistence`
- Improved forecasting efficiency by more than 70%
- Saved approximately 10 person-days of monthly manual work

**Tech:** Hadoop · Spark · Flink · Doris · Spring Boot · MySQL · PySpark

---

### 🤖 AI Agent Architecture Exploration

[![Repository](https://img.shields.io/badge/GitHub-Repository-black?style=flat-square&logo=github)](https://github.com/FAU-wyl/JChatMind-main)

An AI agent application based on Spring AI, RAG, Tool Calling and MCP.

- Implemented ReAct-based autonomous task execution
- Supported multi-turn conversation memory
- Enabled switching between remote models and local Ollama models
- Built a document-upload knowledge base with vector search
- Improved retrieval quality through query expansion and query rewriting
- Integrated tools for email notification, weather forecast and nearby search

---



## 💼 Experience

### Electronic Arts — Backend Developer

`2026.07 – 2026.08`

Focused on full-stack development, backend architecture and AI engineering. Owned the Batch Grant Entitlements system and standardized its core capabilities through MCP.

### Meituan — Big Data Developer

`2022.07 – 2025.09`

- Developed and operated 600+ ETL jobs and 800+ data tables
- Built real-time and offline data pipelines based on Lambda Architecture
- Led data warehouse modeling across ODS → DWD → DWB → DM → APP layers
- Optimized distributed data systems through data governance and performance tuning
- Worked with Hadoop, Spark, Flink, Doris, Spring Boot, MySQL and PySpark

### XCMG Group — Software Developer Intern

`2022.03 – 2022.05`

Built a big data system for the Fire Technology Research Institute, covering multi-source data collection, data warehouse modeling, distributed pipelines, ad-hoc queries and data visualization.

---

## 🎓 Education

### Friedrich-Alexander-Universität Erlangen-Nürnberg

`2025.09 – 2027.05`

M.Sc. Data Science — AI Specialization

### China University of Mining and Technology

`2018.09 – 2022.07`

B.Sc. Data Science and Big Data Technology

---

## 🏆 Awards

- National Encouragement Scholarship, 2019
- Outstanding Student of the School of Computer Science, 2021
- Second-Class Scholarship, China University of Mining and Technology
- “China Pingmei Shenma” Enterprise Scholarship, 2022
- First Prize, Jiangsu Province — Blue Bridge Cup
- Third Prize, National Blue Bridge Cup
- Second Prize, Mathematical Contest in Modeling for American College Students

---

## 📊 GitHub Stats

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=你的用户名&show_icons=true&theme=tokyonight" />
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=你的用户名&layout=compact&theme=tokyonight" />
</p>

---

## 📫 Contact

- GitHub: https://github.com/FAU-wyl/
- Email: beihangw@gmail.com
- LinkedIn: https://www.linkedin.com/in/yulong-wang-693309412/

---

<p align="center">
  Building reliable AI systems with data, backend engineering and intelligent agents.
</p>
