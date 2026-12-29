# Hi, I'm Asim Khan 👋

**Computer Engineering Student | Backend & Systems Engineering**

I'm a final-year Computer Engineering student interested in building backend systems and understanding the infrastructure underneath them.

I primarily work with **Go and Python**, exploring problems around concurrency, databases, Linux, containers, and distributed systems.

I enjoy building things from scratch, figuring out how they work internally, and understanding the engineering trade-offs behind them.

---

## 🛠️ What I'm Building

### 01. Containerix — Self-Hosted Mini PaaS

**Go · Docker · Linux · cgroup v2 · SQLite · Caddy · SSE**

[![Containerix](https://img.shields.io/badge/GitHub-Containerix-181717?style=for-the-badge&logo=github)](https://github.com/Asim9115/containerix)

A lightweight, self-hosted deployment platform that turns a GitHub repository into a running application.

It started with a question:

> What actually happens behind the deploy button on platforms like Render?

That question evolved into building a deployment engine that handles:

- Asynchronous deployment jobs and execution.
- Docker image building and container lifecycle management.
- CPU and memory isolation using Linux cgroup v2.
- Persistent deployment state and port allocation.
- Real-time build and runtime log streaming using SSE.
- Reverse proxy routing with Caddy.
- Startup reconciliation to detect and recover from stale container state.

**Engineering focus:** Container lifecycle management, process isolation, resource allocation, and infrastructure reliability.

---

### 02. Incidentix — Linux Infrastructure Monitoring & Incident Investigation

**Go · Linux · PostgreSQL · systemd · HTTP · Discord**

[![Incidentix](https://img.shields.io/badge/GitHub-Incidentix-181717?style=for-the-badge&logo=github)](https://github.com/Asim9115/incidentix)

A lightweight Linux monitoring agent designed to help understand what is happening inside a server when something goes wrong.

The idea started with another question:

> What happens after an application is deployed, and how do you know when something goes wrong?

Incidentix consists of a Linux agent and a central backend that collect system information and help identify abnormal behaviour.

Implemented and explored:

- CPU, memory, and disk metrics collection through Linux interfaces.
- Rolling-window analysis of collected metrics.
- Local threshold-based incident detection.
- Outbound agent-to-server communication.
- Metrics ingestion and persistence using PostgreSQL.
- Linux system log collection and normalization.
- Incident investigation and alerting workflows.

**Engineering focus:** Linux observability, monitoring pipelines, incident detection, and distributed agent-server communication.

---

### 03. VirtualStox — Real-Time Stock Market Simulator

**React · Django REST Framework · PostgreSQL · Socket.IO · scikit-learn**

A virtual trading platform designed to simulate selected aspects of a real stock trading environment.

Some of the interesting engineering challenges:

- Concurrent BUY/SELL transaction handling.
- PostgreSQL row locking with `select_for_update()`.
- JWT authentication and portfolio-scoped access.
- Real-time market updates using Socket.IO.
- Market-hours and slippage validation.
- Machine learning predictions using technical indicators.
- 210K+ OHLCV records across 42 NSE stocks.

**Engineering focus:** Transaction handling, real-time communication, backend architecture, and data-driven applications.

---

## ⚙️ Tech Stack

**Languages**

![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white)

**Backend & Databases**

![Gin](https://img.shields.io/badge/Gin-008ECF?style=flat-square)
![Django](https://img.shields.io/badge/Django-092E20?style=flat-square&logo=django&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)

**Infrastructure & Tools**

![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonaws&logoColor=white)
![Caddy](https://img.shields.io/badge/Caddy-1F88C0?style=flat-square)

---

## 🧠 Areas of Interest

- Backend architecture and system design
- Database internals and transaction management
- Concurrency and synchronization
- Linux internals and process management
- Containers and resource isolation
- Distributed systems and cloud infrastructure

I care about understanding why a system works, where it can fail, and what trade-offs are involved in designing it.

---

## 💻 Problem Solving

- 340+ LeetCode problems solved.
- Top 100 / 600 — DSA Competition, ACM RAIT Nerul.
- 1st Prize — Build vs Break Competition, AIKTC.

---

## 📚 Currently Exploring

- Distributed systems
- Database internals
- Linux internals
- Backend system design
- Containerization and cloud infrastructure

---

## 📊 GitHub Activity

![GitHub Stats](https://github-readme-stats.vercel.app/api?username=Asim9115&show_icons=true&theme=transparent&hide_border=true&rank_icon=github)

![Top Languages](https://github-readme-stats.vercel.app/api/top-langs/?username=Asim9115&layout=compact&theme=transparent&hide_border=true)

![GitHub Streak](https://streak-stats.demolab.com?user=Asim9115&theme=transparent&hide_border=true)

---

## 🌐 Connect

[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Asim9115)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/asim9115)
[![LeetCode](https://img.shields.io/badge/LeetCode-FFA116?style=for-the-badge&logo=leetcode&logoColor=black)](https://leetcode.com/asim9115)

📧 **Email:** khanasimali20@gmail.com

---

*"Building systems, understanding the internals, and learning by doing."*
