<h1 align="center">Roshan Patil</h1>
<p align="center">
  <strong>Java Backend Developer &nbsp; · &nbsp; Database Systems &nbsp; · &nbsp; Developer Tools</strong><br>
  <sub>MMIT Pune &nbsp; / &nbsp; Computer Engineering ’27 &nbsp; / &nbsp; Open to internships and graduate roles</sub>
</p>

<p align="center">
  <img src="https://skillicons.dev/icons?i=java,spring,postgres,docker" height="44" alt="Java, Spring, PostgreSQL, Docker">
  <img src="https://skillicons.dev/icons?i=react,ts,git,githubactions" height="44" alt="React, TypeScript, Git, GitHub Actions">
</p>

<p align="center">
  <a href="https://roshanpatil.me"><img src="https://img.shields.io/badge/Portfolio-0F766E?style=for-the-badge" alt="Portfolio"></a>
  <a href="https://www.linkedin.com/in/roshan-patil-dev/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge" alt="LinkedIn"></a>
  <a href="mailto:patilroshankishor@gmail.com"><img src="https://img.shields.io/badge/Email-334155?style=for-the-badge&amp;logo=gmail&amp;logoColor=white" alt="Email"></a>
</p>

I build tools that help developers recover from mistakes. With **DBVerse**, I work on restoring selected database changes. With **DevOpsHub**, I help teams trace an incident from the first report to the final fix.

<p align="center">
  <a href="#dbverse">Database benchmarks</a> &nbsp; · &nbsp;
  <a href="https://devopshub-seven.vercel.app">Try DevOpsHub ↗</a> &nbsp; · &nbsp;
  <a href="https://github.com/itsroshan09/DisasterVision-AI#animated-demo">Watch DisasterVision ↗</a>
</p>

## DBVerse

**Version control for PostgreSQL** &nbsp; · &nbsp; Final-year team project  
`Java 21` `JDBC` `PostgreSQL` `Picocli` `JUnit 5`

> A price update overwrites the wrong rows. Orders keep coming in. How do you undo the update without losing the new orders?

Our CLI tracks changes to selected tables so developers can compare versions, work on separate branches and recover individual records. I implemented three-way merging, conflict resolution and schema compatibility checks, then optimized merge and recovery operations.

| Median time on 100,000 rows | Before | After | Reduction |
| :--- | ---: | ---: | ---: |
| Apply a merge | 8.30 s | **4.27 s** | 49% |
| Restore selected data | 4.31 s | **2.60 s** | 40% |

<sub>Isolated PostgreSQL benchmarks for DBVerse CLI v0.6.0. Timings vary by workload and hardware. Team repository is private.</sub>

<details>
<summary><b>How does a three-way merge work?</b></summary>

Suppose two branches start from the same customer record. One changes the city and the other changes the phone number. Comparing both branches with the original row lets DBVerse keep both edits. If both branches change the city to different values, DBVerse flags that column for review.

I also worked on keeping older records comparable after column renames and supported type changes, and on testing and packaging the CLI for Linux and Windows.

</details>

## [DevOpsHub](https://github.com/itsroshan09/DevOpsHub)

**Incident management for engineering teams**  
`Spring Boot` `Spring Security` `Flyway` `React` `TypeScript`

I built the REST API and dashboard for assigning incidents, recording investigation notes and tracking changes in severity. A PostgreSQL audit trail shows who changed what and when.

**What happens when someone signs in twice?** The newest login takes over. The server checks the active session on authenticated requests and revokes the earlier refresh tokens.

[**Open the app ↗**](https://devopshub-seven.vercel.app) &nbsp; · &nbsp; [Read the implementation in PR #2](https://github.com/itsroshan09/DevOpsHub/pull/2) &nbsp; · &nbsp; [CI runs](https://github.com/itsroshan09/DevOpsHub/actions)

<details>
<summary><b>Explore the deployment and testing setup</b></summary>

| Layer | How I built and shipped it |
| --- | --- |
| Dashboard | React and TypeScript on Vercel, with server-side filtering and pagination |
| API | Spring Boot on Render, with separate permissions for admins, responders and viewers |
| Database | PostgreSQL on Neon, with versioned Flyway migrations |
| Delivery | Docker for packaging and GitHub Actions for tests, lint checks and builds |

</details>

## [DisasterVision AI](https://github.com/itsroshan09/DisasterVision-AI)

**Human review of satellite imagery** &nbsp; · &nbsp; IEEE IAMPro follow-up  
`Java 21` `JavaScript` `Canvas` `Random forest`

| Before | Simulated damage |
| :---: | :---: |
| ![Sample neighbourhood with intact roofs](https://github.com/user-attachments/assets/f2f30020-adb9-4b47-a455-e2e4457ab9b5) | ![Same neighbourhood with simulated roof damage](https://github.com/user-attachments/assets/381af3a5-d92f-495e-a858-7e3a02619ecd) |

I worked on the React and TypeScript interface during IEEE IAMPro. In a follow-up Java 21 prototype, reviewers compare image pairs, inspect flagged roofs and export their assessment. The model trains on synthetic examples. Its field accuracy is unknown.

[Watch the demo](https://github.com/itsroshan09/DisasterVision-AI#animated-demo) · [Run locally](https://github.com/itsroshan09/DisasterVision-AI#readme)

## Engineering toolkit

| | Where I use it |
| --- | --- |
| **Backend** | Java, Spring Boot and Spring Security for REST APIs and access control |
| **Data** | SQL, JDBC and Hibernate for persistence, Flyway for schema migrations |
| **Quality** | JUnit 5, Mockito and Maven for testing, GitHub Actions for Linux and Windows builds |
| **Interfaces** | React and TypeScript for dashboards, Picocli for command-line tools |


## Beyond the code

- **IEEE Pune Section** · Secretary, SIGHT Chapter
- **IEEEXtreme 19.0** · Top-performing team at MMIT
- **VIT Pune** · Second place at CodeZila and Best Team at CodeVerse

I’m looking for a team working on Java backends, databases or developer tools. [Get in touch →](mailto:patilroshankishor@gmail.com)

