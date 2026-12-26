# Roshan Kishor Patil

Java backend and full-stack developer · Computer Engineering at MMIT Pune

[Portfolio](https://itsroshan09.github.io/portfolio/) · [LinkedIn](https://www.linkedin.com/in/roshan-patil-dev/) · [Email](mailto:patilroshankishor@gmail.com)

I build software around a question I keep running into in team projects. When data changes, how can we explain what happened and recover from mistakes?

## Selected engineering projects

| Project | What to look for |
| --- | --- |
| [DevOpsHub](https://github.com/itsroshan09/DevOpsHub) | A Spring Boot incident tracker with an audit trail. The integration tests cover rolling back a status change if its audit record cannot be saved. |
| [DBVerse CLI](https://github.com/BaranguleSHAMBHU/DBVerse-CLI) | A team project bringing commits, branches and row-level comparisons to PostgreSQL. My work includes branch merging and compatibility across schema changes. |
| [ReconcileX](https://github.com/itsroshan09/ReconcileX) | A local reconciliation tool for competing payment claims. Browser modules handle matching and a Java API stores review sessions. |
| [DisasterVision](https://github.com/itsroshan09/DisasterVision) | An IEEE IAMPro team prototype for paired satellite imagery. I worked on the React and TypeScript upload experience. |

## How I approach a backend problem

I start by writing down what must remain true after an operation fails. In DevOpsHub, an incident status and the corresponding audit entry need to agree. In ReconcileX, the same receipt cannot settle two competing claims. In DBVerse, historical rows need to remain interpretable after a schema change.

Three places to see that reasoning in code and documentation are

- [Incident rollback integration test](https://github.com/itsroshan09/DevOpsHub/blob/main/src/test/java/com/roshan/devopshub/incident/IncidentAuditTransactionIntegrationTest.java) · what happens when recording the audit event fails
- [Matching rules](https://github.com/itsroshan09/ReconcileX/blob/main/docs/matching-algorithm.md) · why even a perfect score can require manual review
- [DBVerse CLI](https://github.com/BaranguleSHAMBHU/DBVerse-CLI) · how our team approaches version history and recovery in PostgreSQL

## Experience and education

I’m studying Computer Engineering at MMIT Pune with honours in Machine Learning and Data Science. During web development training at Sumago Infotech, I worked on CollegePro. Later, through IEEE IAMPro, I worked on the React and TypeScript interface for DisasterVision.

## Other work

- [CollegePro](https://github.com/itsroshan09/CollegePro) brings staff, student records and marksheets into a Django portal.
- [QR Attendance](https://github.com/itsroshan09/QRAttendance) pairs QR generation and scanning across two Android roles.
- [Clonus](https://github.com/itsroshan09/Clonus) explores how changes in a fictional health profile affect a rule-based score.

## Tools I use

**Backend** · Java, Spring Boot, Spring Security, JPA, PostgreSQL, Flyway, Python and Django  
**Frontend** · React, TypeScript and Tailwind CSS  
**Development and testing** · Git, Maven, Docker, JUnit and Postman

## Recognition

- Second place at CodeZila, VIT Pune
- Best Team at the CodeVerse 24-hour hackathon, VIT Pune
- Best Performing Team at MMIT in IEEEXtreme 19.0
