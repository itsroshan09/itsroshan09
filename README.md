# Hi, I'm Roshan Patil 👋

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0e75b6&height=250&section=header&text=Roshan%20Patil&fontSize=80&animation=fadeIn&fontAlignY=35&desc=Java%20%7C%20Full%20Stack%20%7C%20Backend%20Developer&descAlignY=55&descAlign=50" width="100%" alt="Roshan Patil profile banner"/>

<img src="https://readme-typing-svg.herokuapp.com?font=Fira+Code&weight=600&size=22&pause=1000&color=3F51B5&center=true&vCenter=true&width=600&lines=Java+Backend+Developer;Full+Stack+Application+Developer;Building+Real-World+Projects;Learning+System+Design+%26+Architecture" alt="Typing SVG"/>

<br/><br/>

<a href="https://www.linkedin.com/in/roshan-patil-dev/">
<img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/>
</a>
<a href="mailto:patilroshankishor@gmail.com">
<img src="https://img.shields.io/badge/Gmail-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/>
</a>
<a href="https://github.com/itsroshan09">
<img src="https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/>
</a>

<br/><br/>

<i>"Building practical software through clean code, strong fundamentals, and continuous learning."</i>

</div>

---

## 👨‍💻 About Me

<img align="right" src="https://media.giphy.com/media/M9gbBd9nbDrOTu1Mqx/giphy.gif" width="180" alt="Developer animation"/>

- 🎓 Computer Engineering student.
- 💻 Interested in Java backend and full-stack development.
- 🚀 Building real-world web and Android applications.
- 🏗️ Learning software architecture, Hibernate, Spring Boot, and system design.
- 🔐 Interested in authentication, database design, API development, and application security.
- 🧪 Focused on writing testable and maintainable code.
- 🌱 Continuously improving my engineering and problem-solving skills.

**Current focus:** Building production-style Java applications using Spring Boot, PostgreSQL, React, and TypeScript, and developing DBVerse, a Git-inspired database version control system.

<br clear="right"/>

## 🏆 Achievements

- 🥈 **2nd Place** — CodeZila Hackathon, VIT Pune.
- 👥 **Best Team** — CodeVerse Hackathon.
- 🚀 Built and explored **20+ projects** across different technologies.

---

## 🚀 Featured Projects

### 1. DevOpsHub — Engineering Incident Management Platform

<a href="https://devopshub-seven.vercel.app">
<img src="https://img.shields.io/badge/Live%20Demo-Visit%20Application-0e75b6?style=for-the-badge" alt="Live Demo"/>
</a>
<a href="https://github.com/itsroshan09/DevOpsHub">
<img src="https://img.shields.io/badge/Source%20Code-GitHub-black?style=for-the-badge&logo=github" alt="Source Code"/>
</a>

A full-stack incident management application that centralizes incident reporting, assignment, investigation, tracking, and resolution.

**Technology Stack:**

- Java 21, Spring Boot 4
- Spring Security, Spring Data JPA, Hibernate
- PostgreSQL, Flyway
- React, TypeScript, Vite
- Docker, GitHub Actions
- Render, Neon, Vercel

**Key Engineering Features:**

- Role-based authorization with ADMIN, RESPONDER, and VIEWER roles.
- Incident lifecycle and severity management.
- Incident assignment and investigation updates.
- Audit events and activity tracking.
- JWT authentication and refresh-token handling.
- Database migrations using Flyway.
- Automated backend and frontend tests.
- Production deployment with separate frontend and backend services.

**Verified Quality Metrics:**

| Metric | Result |
|---|---:|
| Backend automated tests | 155 passed |
| Frontend automated tests | 22 passed |
| Total automated tests | **177 passed** |
| Frontend lint | Passed |
| Frontend production build | Passed |
| GitHub Actions CI | Passed |

**Architecture:** Modular Monolith.

### 2. DBVerse — Git-Inspired Database Version Control System

<a href="https://github.com/BaranguleSHAMBHU/DBVerse-CLI">
<img src="https://img.shields.io/badge/Source%20Code-GitHub-black?style=for-the-badge&logo=github" alt="DBVerse source code"/>
</a>
<a href="https://github.com/BaranguleSHAMBHU/DBVerse-CLI/actions">
<img src="https://img.shields.io/badge/CI-GitHub%20Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white" alt="DBVerse CI"/>
</a>
<img src="https://img.shields.io/badge/Version-0.6.0-6DB33F?style=for-the-badge" alt="DBVerse version 0.6.0"/>

A collaborative final-year engineering project that brings Git-inspired version control to existing PostgreSQL databases. DBVerse provides a local middleware layer for tracking, comparing, branching, merging, and selectively recovering database changes without replacing PostgreSQL.

**Technology Stack:**

- Java 21, Picocli, JDBC
- PostgreSQL 16+
- Maven, JUnit 5
- Docker, GitHub Actions
- SHA-256 content-addressed local storage

**Key Engineering Features:**

- Row-level commits, version history, and historical state reconstruction.
- Isolated database branches and transaction-aware three-way merging.
- Column-level conflict detection and persistent conflict resolution.
- Dependency-aware selective recovery with foreign-key validation.
- Transaction capture, audit history, and durable checkpoints.
- History-aware schema evolution, including supported column additions, renames, and datatype widening.
- Schema-aware historical comparisons and branch merging.
- Preview-based transactional execution, stale-plan protection, and crash recovery for supported operations.
- Cross-platform CLI distribution with SHA-256 archive verification.

**My Contributions:**

- Implemented branch merging, conflict resolution, and transactional merge execution.
- Developed history-aware schema evolution and schema compatibility validation.
- Implemented production benchmarking and optimized merge and recovery performance.
- Improved modularity, repository integrity, and transaction reliability.
- Implemented automated CI/CD verification and cross-platform distribution packaging.

**Verified Quality and Performance Metrics:**

| Metric | Result |
|---|---:|
| Full regression suite | **699 passed** |
| Failures, errors, and skipped tests | 0 |
| Benchmark scale | **100,000 rows** |
| Merge apply median at 100,000 rows | ~8.30 s → ~4.27 s |
| Recovery apply median at 100,000 rows | ~4.31 s → ~2.60 s |
| Linux and Windows CI checks | Passed |
| Versioned distribution | v0.6.0 |

*Performance results are from isolated PostgreSQL benchmark workloads; timings depend on the environment and workload.*

**Architecture:** Modular Java CLI with a PostgreSQL integration layer, content-addressed storage, schema history, merge engine, and recovery engine.

**Current Status:** Core database version control and production engineering are completed. Remote repository synchronization, team collaboration, and a web management platform are planned next.

### 3. More Projects

Explore my other projects covering web development, Android applications, programming, and database-driven applications.

👉 [Explore all my GitHub repositories](https://github.com/itsroshan09?tab=repositories)

---

## 🛠️ Technical Skills

### Programming Languages

<p>
<img src="https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java"/>
<img src="https://img.shields.io/badge/Python-3670A0?style=for-the-badge&logo=python&logoColor=white" alt="Python"/>
<img src="https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white" alt="C++"/>
</p>

### Backend Development

<p>
<img src="https://img.shields.io/badge/Spring%20Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white" alt="Spring Boot"/>
<img src="https://img.shields.io/badge/Spring%20Security-6DB33F?style=for-the-badge&logo=springsecurity&logoColor=white" alt="Spring Security"/>
<img src="https://img.shields.io/badge/Hibernate-59666C?style=for-the-badge&logo=hibernate&logoColor=white" alt="Hibernate"/>
<img src="https://img.shields.io/badge/REST%20APIs-02569B?style=for-the-badge" alt="REST APIs"/>
<img src="https://img.shields.io/badge/Django-092E20?style=for-the-badge&logo=django&logoColor=white" alt="Django"/>
</p>

### Frontend Development

<p>
<img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React"/>
<img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript"/>
<img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript"/>
<img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5"/>
<img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white" alt="CSS3"/>
<img src="https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white" alt="Tailwind CSS"/>
</p>

### Databases

<p>
<img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL"/>
<img src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white" alt="MySQL"/>
<img src="https://img.shields.io/badge/Firebase-039BE5?style=for-the-badge&logo=firebase&logoColor=white" alt="Firebase"/>
</p>

### Tools & DevOps

<p>
<img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white" alt="Git"/>
<img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/>
<img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker"/>
<img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white" alt="GitHub Actions"/>
<img src="https://img.shields.io/badge/Maven-C71A36?style=for-the-badge&logo=apachemaven&logoColor=white" alt="Maven"/>
<img src="https://img.shields.io/badge/IntelliJ_IDEA-000000?style=for-the-badge&logo=intellijidea&logoColor=white" alt="IntelliJ IDEA"/>
</p>

---

## 🎯 Current Learning Goals

- Strengthening Java and object-oriented programming fundamentals.
- Deepening Hibernate and Spring Data JPA knowledge.
- Building secure REST APIs with Spring Security.
- Understanding database transactions and query optimization.
- Improving automated testing and CI/CD practices.
- Learning software architecture and system design.
- Building reliable and maintainable full-stack applications.

---

## 🤝 Let's Connect

I'm interested in connecting with developers, collaborating on meaningful projects, and learning from the engineering community.

<div align="center">

<a href="https://www.linkedin.com/in/roshan-patil-dev/">
<img src="https://img.shields.io/badge/Connect%20on%20LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/>
</a>

<a href="mailto:patilroshankishor@gmail.com">
<img src="https://img.shields.io/badge/Send%20an%20Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/>
</a>

<br/><br/>

<i>Thanks for visiting my profile! Let's build something meaningful. 🚀</i>

</div>
