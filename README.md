<div align="center">

# Vishwa Bandhu

### Aspiring Java Backend Developer | Spring Boot | REST APIs | MySQL

[![GitHub](https://img.shields.io/badge/GitHub-Vishwa--Bandhu1-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/Vishwa-Bandhu1)
[![Featured Project](https://img.shields.io/badge/Featured_Project-SplitMate-6DB33F?style=flat-square&logo=springboot&logoColor=white)](https://github.com/Vishwa-Bandhu1/SplitMate)

</div>

---

## About Me

I am a fresher focused on **Java Backend Development**, building clean, maintainable, and transactionally consistent REST APIs with **Spring Boot**, **Spring Security**, **Spring Data JPA / Hibernate**, and **MySQL**.

I enjoy solving real-world backend engineering problems—designing normalized relational schemas, enforcing authentication and role-based authorization, handling monetary calculations accurately with `BigDecimal`, and verifying behavior through automated unit and integration tests.

- **Target Roles:** Java Backend Developer · Java Developer · Spring Boot Developer (Fresher / Entry-Level)
- **Primary Project:** [SplitMate – Smart Expense Sharing & Settlement Platform](https://github.com/Vishwa-Bandhu1/SplitMate)
- **Core Focus:** Layered architecture, REST API design, JWT security, database consistency, and testable code

---

## Education

- **Degree:** B.Tech in Computer Science and Engineering
- **University:** Model Institute of Engineering and Technology
- **Graduation Year:** [Graduation Year]

---

## Technical Skills

**Backend Development**

![Java 17](https://img.shields.io/badge/Java-17-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Core Java](https://img.shields.io/badge/Core_Java-OOP_%7C_Collections_%7C_Streams-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![Spring Security](https://img.shields.io/badge/Spring_Security-6DB33F?style=flat-square&logo=springsecurity&logoColor=white)
![Spring Data JPA](https://img.shields.io/badge/Spring_Data_JPA-6DB33F?style=flat-square&logo=spring&logoColor=white)
![Hibernate](https://img.shields.io/badge/Hibernate-59666C?style=flat-square&logo=hibernate&logoColor=white)
![REST APIs](https://img.shields.io/badge/REST_APIs-JSON_%7C_Validation-009688?style=flat-square)
![JWT](https://img.shields.io/badge/JWT-Authentication-000000?style=flat-square&logo=jsonwebtokens&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-C71A36?style=flat-square&logo=apachemaven&logoColor=white)

**Databases**

![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)

**Testing, API Documentation & Tools**

![JUnit Jupiter](https://img.shields.io/badge/JUnit_Jupiter-25A162?style=flat-square&logo=junit5&logoColor=white)
![Mockito](https://img.shields.io/badge/Mockito-Unit_Testing-78A641?style=flat-square)
![Swagger](https://img.shields.io/badge/Swagger-OpenAPI_3-85EA2D?style=flat-square&logo=swagger&logoColor=black)
![Postman](https://img.shields.io/badge/Postman-FF6C37?style=flat-square&logo=postman&logoColor=white)
![IntelliJ IDEA](https://img.shields.io/badge/IntelliJ_IDEA-000000?style=flat-square&logo=intellijidea&logoColor=white)
![MySQL Workbench](https://img.shields.io/badge/MySQL_Workbench-4479A1?style=flat-square&logo=mysql&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

---

## Featured Project

### [SplitMate – Smart Expense Sharing & Settlement Platform](https://github.com/Vishwa-Bandhu1/SplitMate)

A Splitwise-inspired backend REST API featuring **23 paths / 32 API operations** across authentication, user profiles, groups, expenses, balances, debt simplification, settlements, dashboards, and administration.

- **Verified Tech Stack:** Java 17 · Spring Boot `4.1.0` · Spring Security · JWT (`jjwt 0.13.0`) · Spring Data JPA · Hibernate · MySQL · Maven Wrapper · Springdoc OpenAPI `3.0.3` · JUnit Jupiter · Mockito
- **Container Configuration:** Multi-stage `Dockerfile` and `docker-compose.yml` included *(Docker execution and cloud deployment not yet performed)*
- **Verified Engineering Highlights:**
  - **Authentication & Security:** BCrypt password hashing (`BCryptPasswordEncoder`), stateless JWT authentication, `ROLE_USER` enforced on public signup, and persistent token revocation via the `revoked_tokens` table (unique `token_jti` constraint).
  - **Group & Membership Rules:** Creator auto-membership, duplicate prevention, soft-removal/reactivation, and guards blocking removal of unsettled members or deletion of unsettled groups.
  - **Exact `BigDecimal` Splitting:** Supports **EQUAL** (deterministic remainder distribution), **EXACT** (sum validation), and **PERCENTAGE** (Largest Remainder Method using exact `movePointLeft(2)` decimal shifting).
  - **Balance Engine:** SQL/JPQL `GROUP BY` aggregations computing net balances from expenses and completed settlements without loading raw rows into memory.
  - **Debt Simplification:** Decoupled greedy algorithm using dual `PriorityQueue` max-heaps (`O(N log N)` time) to minimize suggested repayments without modifying historical records.
  - **Concurrency-Safe Settlements:** Uses JPA `@Lock(LockModeType.PESSIMISTIC_WRITE)` on the group row to prevent concurrent double-settlements, plus overpayment and party-authorization checks.
  - **Admin APIs (`ROLE_ADMIN` Only):** Five endpoints (`/api/admin/users`, `/statistics`, `/groups`, `/expenses`, `/settlements`) secured by both `SecurityConfig` (`.hasRole("ADMIN")`) and `@PreAuthorize("hasRole('ADMIN')")`, returning DTOs with no password hashes.
  - **Automated Verification:** **35 tests across 16 test suites passing** on Java 17 (`0` failures, `0` errors, `0` skipped) via Maven Wrapper (`.\mvnw.cmd clean package`).
- **Repository:** [github.com/Vishwa-Bandhu1/SplitMate](https://github.com/Vishwa-Bandhu1/SplitMate)

---

## Currently Learning

- Writing scalable Spring Boot services and optimizing SQL queries and indexes
- Containerized development workflows with Docker and CI/CD basics
- Caching patterns and backend system design fundamentals
- Strengthening Core Java, Data Structures & Algorithms, and problem-solving

---

## GitHub Statistics

<p align="center">
  <img height="165" src="https://github-readme-stats-fast.vercel.app/api?username=Vishwa-Bandhu1&show_icons=true&theme=github_dark&hide_border=true" alt="GitHub statistics card for Vishwa-Bandhu1" />
  <img height="165" src="https://github-readme-stats-fast.vercel.app/api/top-langs/?username=Vishwa-Bandhu1&layout=compact&theme=github_dark&hide_border=true" alt="Most used programming languages card for Vishwa-Bandhu1" />
</p>

<p align="center">
  <img src="https://streak-stats.demolab.com/?user=Vishwa-Bandhu1&theme=github-dark-blue&hide_border=true" alt="GitHub contribution streak card for Vishwa-Bandhu1" />
</p>

*If any external statistics card is temporarily unavailable, view live activity directly on my [GitHub Profile](https://github.com/Vishwa-Bandhu1) and [Repositories](https://github.com/Vishwa-Bandhu1?tab=repositories).*

---

## Connect With Me

- **GitHub:** [github.com/Vishwa-Bandhu1](https://github.com/Vishwa-Bandhu1)
