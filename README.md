# Prayag Srivastava

**Software Engineer | Backend & Distributed Systems | AI Systems Builder**

B.Tech Computer Science student at **IIIT Nagpur (2024–2028)**, passionate about building reliable backend systems, distributed infrastructure, and intelligent AI applications.

I enjoy working at the intersection of systems engineering and applied AI — from designing fault-tolerant job queues and optimizing database operations to building multi-agent systems that solve real-world problems.

Currently exploring distributed systems, concurrency, database internals, and production-grade AI architectures.

---

## Current Focus

- Building **Dispatch**, a distributed background job queue in Go and PostgreSQL.
- Developing multi-agent AI systems using LangGraph, RAG, and LLM orchestration.
- Deepening my understanding of concurrency, operating systems, database internals, and system design.
- Solving Data Structures and Algorithms problems and improving competitive programming skills.

---

## Featured Projects

### 1. Dispatch — Distributed Background Job Queue

**Go | PostgreSQL | Docker | Testcontainers | Prometheus | Grafana**

Designed and built a distributed background job processing system in Go, using PostgreSQL as the persistent queue and coordination layer.

- Implemented authenticated, idempotent job submission with transactional database operations.
- Engineered concurrent job claiming using PostgreSQL `FOR UPDATE SKIP LOCKED`.
- Built lease-based execution with periodic heartbeats and automatic recovery of abandoned jobs.
- Implemented attempt-based fencing tokens to prevent stale workers from modifying jobs after ownership changes.
- Developed automatic retries with exponential backoff, jitter, dead-letter handling, and job replay.
- Secured webhook delivery using HMAC-SHA256 signatures, timestamp-based replay protection, and SSRF safeguards.
- Added observability through Prometheus metrics, Grafana dashboards, structured logging, and Go pprof.
- Explored additional capabilities through eight extensions, including queue optimizations, notifications, scheduling, and a React monitoring dashboard.

**Key Engineering Concepts:** Distributed coordination, concurrency control, fault tolerance, database transactions, at-least-once delivery, and system observability.

[GitHub Repository](https://github.com/Prayag-Srivastava/Dispatch)

### 2. PitchProbe — Multi-Agent AI Research Platform

**LangGraph | LangChain | FastAPI | Next.js | PostgreSQL | Redis | ChromaDB**

Built a multi-agent AI startup analyst that automates startup, market, competitor, and risk research to generate structured investment memos.

- Designed a multi-agent architecture with parallel market, risk, and team analysis agents.
- Implemented fact-checking, critic, and debate agents with iterative revision loops.
- Integrated RAG over uploaded pitch decks using ChromaDB and vector embeddings.
- Implemented human-in-the-loop approval with PostgreSQL checkpointing.
- Built real-time agent streaming using Socket.io and BullMQ/Redis.
- Implemented per-agent model routing, token budgets, and Groq-to-Gemini failover.
- Added 129 automated tests in CI.

**Key Engineering Concepts:** Multi-agent orchestration, RAG, tool calling, agent coordination, checkpointing, and LLM reliability.

[Live Application](https://pitchprobe.vercel.app/) | [GitHub Repository](https://github.com/Prayag-Srivastava/pitchprobe)

### 3. Prashikshan — AI-Powered Internship Management Platform

**React | Next.js | Node.js | Express.js | PostgreSQL | Gemini API**

Built an AI-powered, NEP-compliant internship management platform as part of the team that won Smart India Hackathon 2025.

- Developed a full-stack platform covering authentication, internship applications, tracking, and dashboards.
- Integrated Gemini API with structured JSON output for skill-gap analysis and personalized learning roadmaps.
- Implemented intelligent internship matching and automated report generation.
- Contributed to AI modules, REST API integration, and database schema design.

**Achievement:** National Winner — Smart India Hackathon 2025.

---

## Experience

### Software Developer Intern — Teckybot

**January 2026 – July 2026**

Worked on Bharat Tech League (BTL) 2026, a nationwide hackathon management platform, as part of a six-member core technical team.

- Led frontend development using React, Next.js, TypeScript, Tailwind CSS, and ShadCN UI.
- Built modular interfaces for participant, judge, and administrator dashboards.
- Engineered RESTful APIs using Node.js, Express.js, PostgreSQL, and Prisma ORM.
- Optimized database performance through connection pool tuning and query optimization identified using k6 load testing.
- Integrated Razorpay payment webhooks and AWS S3 storage.
- Managed multi-service deployment across Vercel, Render, and Supabase using Docker and Git.

---

## Technical Skills

**Languages**

Go, C++, Python, TypeScript, JavaScript, C, SQL

**Backend & Systems**

Go, Node.js, Express.js, FastAPI, REST APIs, WebSockets, Socket.io, BullMQ, Concurrency, Distributed Systems

**Frontend**

React.js, Next.js, Tailwind CSS, ShadCN UI

**AI & LLM Engineering**

LangChain, LangGraph, Multi-Agent Systems, RAG, Vector Embeddings, ChromaDB, Tool Calling, Human-in-the-Loop, Structured Outputs

**Databases & Infrastructure**

PostgreSQL, Redis, Prisma ORM, AWS EC2, AWS S3, Supabase, Neon, Docker

**Developer Tools**

Git, GitHub, Linux, Postman, k6, Testcontainers, CI/CD

**Computer Science Fundamentals**

Data Structures & Algorithms, Object-Oriented Programming, DBMS, Operating Systems, Computer Networks, Database Transactions

---

## Achievements

- **National Winner — Smart India Hackathon 2025:** Built Prashikshan, an AI-powered internship management platform.
- **Singapore–India Hackathon 2026:** Selected among the Top 60 students across India to represent India at the 4th Singapore–India Hackathon, hosted at Singapore Management University.
- **CodeChef 3-Star:** Competitive programmer with a rating of 1614.
- **Runner-up:** Maze Solver Robot Competition at Abhikalpan, IIIT Jabalpur.
- **Academic Excellence:** CGPA of 8.75/10 through Semester V at IIIT Nagpur.
- **Class XII:** 97.2% in CBSE board examinations.

---

## GitHub Statistics

\<p align="center">   \<img src="[https://github-readme-stats.vercel.app/api?username=Prayag-Srivastava&show_icons=true&theme=tokyonight&hide_border=true&count_private=true](https://github-readme-stats.vercel.app/api?username=Prayag-Srivastava\&show_icons=true\&theme=tokyonight\&hide_border=true\&count_private=true)" height="165" alt="GitHub Statistics"/>   \<img src="[https://github-readme-stats.vercel.app/api/top-langs/?username=Prayag-Srivastava&layout=compact&theme=tokyonight&hide_border=true](https://github-readme-stats.vercel.app/api/top-langs/?username=Prayag-Srivastava\&layout=compact\&theme=tokyonight\&hide_border=true)" height="165" alt="Most Used Languages"/> \</p>

---

## Connect With Me

\<p align="left">   \<a href="[https://www.linkedin.com/in/prayag-srivastava-30b57a333/](https://www.linkedin.com/in/prayag-srivastava-30b57a333/)">     \<img src="[https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge\&logo=linkedin\&logoColor=white)" alt="LinkedIn"/>   \</a>   \<a href="[https://github.com/Prayag-Srivastava](https://github.com/Prayag-Srivastava)">     \<img src="[https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white](https://img.shields.io/badge/GitHub-181717?style=for-the-badge\&logo=github\&logoColor=white)" alt="GitHub"/>   \</a>   \<a href="[https://www.codechef.com/users/prayag_161](https://www.codechef.com/users/prayag_161)">     \<img src="[https://img.shields.io/badge/CodeChef-5B4638?style=for-the-badge&logo=codechef&logoColor=white](https://img.shields.io/badge/CodeChef-5B4638?style=for-the-badge\&logo=codechef\&logoColor=white)" alt="CodeChef"/>   \</a>   \<a href="mailto\:srivastavaprayag16\@gmail.com">     \<img src="[https://img.shields.io/badge/Gmail-EA4335?style=for-the-badge&logo=gmail&logoColor=white](https://img.shields.io/badge/Gmail-EA4335?style=for-the-badge\&logo=gmail\&logoColor=white)" alt="Gmail"/>   \</a> \</p>

---

\<p align="center">
&#x20; \<i>Building systems, understanding what happens underneath, and making things work at scale.\</i>
\</p>
