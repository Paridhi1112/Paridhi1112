<h1 align="center"><img src="assets/profile-hero.svg" width="100%" alt="Paridhi Goyal — Software Engineer, Backend and Distributed Systems" /></h1>

<div align="center">

[![Typing SVG](https://readme-typing-svg.herokuapp.com?font=Fira+Code&size=20&pause=1500&color=2E9EF7&center=true&vCenter=true&width=650&lines=Software+Engineer;Backend+%26+Distributed+Systems;Open-Source+Contributor;Data+Engineering+%26+Applied+AI)](https://git.io/typing-svg)

[![Portfolio](https://img.shields.io/badge/Portfolio-24292F?style=for-the-badge&logo=vercel&logoColor=white)](https://paridhi-goyal-portfolio.vercel.app/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/paridhigoyal11/)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:paridhi.goyal1112@gmail.com)
[![LeetCode](https://img.shields.io/badge/LeetCode-FFA116?style=for-the-badge&logo=leetcode&logoColor=white)](https://leetcode.com/u/Paridhi11/)

📍 Seattle, WA · 🎓 Rensselaer Polytechnic Institute · 💻 Oracle engineering experience

**Reliable systems. Meaningful contributions. Continuous learning.**

[About](#-about-me) · [Open Source](#-open-source-contributions) · [Experience](#-experience) · [Toolbox](#-tech-stack) · [Projects](#-featured-projects) · [Activity](#-coding--community-activity)

</div>

---

## 🚀 About Me

I'm a software engineer passionate about building **reliable backend systems, distributed data infrastructure and AI-powered developer tools**. I enjoy investigating complex failures, understanding architectural trade-offs and turning that understanding into maintainable code.

- 🌍 **Open source:** Contributing to StarRocks, Apache Airflow, Apache NiFi, Spring Tools and Firecrawl. I value giving back, learning from maintainers and collaborating with the developer community.
- 🌱 **Currently exploring:** Database internals, concurrency, resilient data pipelines, system design and agentic AI.
- 🤖 **Learning with AI:** I use Claude Code and ChatGPT to deepen my understanding of unfamiliar codebases, explore designs and strengthen my testing and debugging skills. I independently review and validate the code I contribute.

<p align="center"><img src="assets/engineering-flow.svg" width="100%" alt="Engineering workflow: investigate, design and implement, test and validate, contribute upstream, and iterate on feedback." /></p>

## 🌍 Open-Source Contributions

[![Merged PRs](https://img.shields.io/badge/Upstream-6%2B_Merged_PRs-238636?style=flat-square&logo=github&logoColor=white)](https://github.com/search?q=is%3Apr+author%3AParidhi1112+-user%3AParidhi1112+is%3Amerged&type=pullrequests)
[![All PRs](https://img.shields.io/badge/Explore-All_Contributions-0969DA?style=flat-square&logo=github&logoColor=white)](https://github.com/search?q=is%3Apr+author%3AParidhi1112+-user%3AParidhi1112&type=pullrequests)

| Selected upstream work | Engineering challenge |
| :--- | :--- |
| [Apache Airflow #78902](https://github.com/apache/airflow/pull/78902) · **Merged** | Prevented triggerer heartbeat starvation using bounded event processing while preserving FIFO ordering and persistence semantics. |
| [StarRocks #86845](https://github.com/StarRocks/starrocks/pull/86845) · **Merged** | Fixed Iceberg MERGE routing by replacing positional column access with stable slot IDs. **15/15 focused tests passed.** |
| [Apache Airflow #79391](https://github.com/apache/airflow/pull/79391) · **Merged** | Corrected Kinesis checkpoint recovery to avoid skipped records after triggerer restarts. **51 unit tests passed locally.** |
| [Apache NiFi #12099](https://github.com/apache/nifi/pull/12099) · Submitted | Addressed stale session-factory references across processor restarts. **43 JUnit tests passed locally.** |

### All upstream contributions by repository

Expand each repository to explore my pull requests.

<details>
<summary><b>StarRocks</b> — 9 PRs · 3 merged</summary>

| PR | Contribution | Status |
| :--- | :--- | :--- |
| [#87550](https://github.com/StarRocks/starrocks/pull/87550) | Skip unavailable FEs during external table refresh | **Merged** |
| [#86845](https://github.com/StarRocks/starrocks/pull/86845) | Use slot ID for the Iceberg op code column | **Merged** |
| [#85450](https://github.com/StarRocks/starrocks/pull/85450) | Fix hidden path handling in remove_orphan_files | **Merged** |
| [#88042](https://github.com/StarRocks/starrocks/pull/88042) | Avoid deadlock when altering partition retention condition | Open |
| [#87608](https://github.com/StarRocks/starrocks/pull/87608) | Ensure deterministic ordering of Iceberg partition fields | Open |
| [#87527](https://github.com/StarRocks/starrocks/pull/87527) | Fix correlated subquery field resolution in nested joins | Open |
| [#87265](https://github.com/StarRocks/starrocks/pull/87265) | Fix IS_DEFAULT reporting in applicable_roles and role_edges | Open |
| [#86779](https://github.com/StarRocks/starrocks/pull/86779) | Fix incorrect COUNT DISTINCT rewrite using MV arrays | Open |
| [#85877](https://github.com/StarRocks/starrocks/pull/85877) | Clean up orphan tablets on concurrent CREATE TABLE IF NOT EXISTS | Open |

[View my contributions to StarRocks](https://github.com/StarRocks/starrocks/pulls?q=is%3Apr+author%3AParidhi1112)

</details>

<details>
<summary><b>Apache Airflow</b> — 8 PRs · 3 merged</summary>

| PR | Contribution | Status |
| :--- | :--- | :--- |
| [#79391](https://github.com/apache/airflow/pull/79391) | Preserve Kinesis shard recovery position after triggerer restart | **Merged** |
| [#79314](https://github.com/apache/airflow/pull/79314) | Prevent DynamoDBValueSensorTrigger from being used as an asset watcher | **Merged** |
| [#78902](https://github.com/apache/airflow/pull/78902) | Fix triggerer heartbeat starvation during event bursts | **Merged** |
| [#79719](https://github.com/apache/airflow/pull/79719) | Log Kafka broker errors for shared stream watchers | Open |
| [#79427](https://github.com/apache/airflow/pull/79427) | Avoid full Dag deserialization for partitioned asset events | Open |
| [#79326](https://github.com/apache/airflow/pull/79326) | Clarify HttpEventTrigger polling intervals and request timeouts | Open |
| [#79304](https://github.com/apache/airflow/pull/79304) | Handle malformed JSON in SQS JSONPath filtering | Open |
| [#79226](https://github.com/apache/airflow/pull/79226) | Fix trigger cleanup SDK calls hanging during triggerer shutdown | Open |

[View my contributions to Apache Airflow](https://github.com/apache/airflow/pulls?q=is%3Apr+author%3AParidhi1112)

</details>

<details>
<summary><b>Apache NiFi</b> — 1 PR · 0 merged</summary>

| PR | Contribution | Status |
| :--- | :--- | :--- |
| [#12099](https://github.com/apache/nifi/pull/12099) | NIFI-16684 Reset ListenHTTP session factory on scheduling | Open |

[View my contributions to Apache NiFi](https://github.com/apache/nifi/pulls?q=is%3Apr+author%3AParidhi1112)

</details>

<details>
<summary><b>Spring Tools</b> — 1 PR · 0 merged</summary>

| PR | Contribution | Status |
| :--- | :--- | :--- |
| [#2142](https://github.com/spring-projects/spring-tools/pull/2142) | GH-2128: Fix Lombok-aware bean injection completion | Open |

[View my contributions to Spring Tools](https://github.com/spring-projects/spring-tools/pulls?q=is%3Apr+author%3AParidhi1112)

</details>

<details>
<summary><b>Firecrawl</b> — 2 PRs · 0 merged</summary>

| PR | Contribution | Status |
| :--- | :--- | :--- |
| [#6380](https://github.com/firecrawl/firecrawl/pull/6380) | feat(tests): add max_concurrency unit tests for sync crawl request preparation | Open |
| [#6182](https://github.com/firecrawl/firecrawl/pull/6182) | fix(python-sdk): allow nullable max concurrency | Open |

[View my contributions to Firecrawl](https://github.com/firecrawl/firecrawl/pulls?q=is%3Apr+author%3AParidhi1112)

</details>

*Status snapshot: December 30, 2026. Follow the linked PRs for the latest status.*

---

## 💼 Experience

### Software Engineer — Oracle
*Aug 2024 – Aug 2025*

- Architected event-driven data pipelines processing **100K+ AES-encrypted records monthly** with **99.9% accuracy**.
- Redesigned eight Oracle Integration Cloud services using idempotent REST APIs and eventual consistency, improving throughput by **30%** and enabling horizontal scalability to **3M+ daily transaction events**.
- Built an LLM-powered documentation platform that reduced client onboarding time by **70%**.

### Global client experience

Across my professional engagements, I have contributed to enterprise solutions for clients including **Kaiser Permanente, Oracle, GE Vernova, GE HealthCare, GE Aerospace, Whitbread, Staffbase, Workday, PwC and Salesforce**, as well as UK policing and defense-sector projects. These engagements span healthcare, energy, aerospace and aviation, enterprise technology, hospitality and public-sector domains across different regions.

## 💻 Tech Stack

**Java · Python · Distributed Systems · Apache NiFi · Airflow · ELK Stack · Applied AI**

<details>
<summary><strong>🧰 Explore my complete engineering toolbox</strong></summary>

**Languages & Backend**

![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Python](https://img.shields.io/badge/Python-3670A0?style=flat-square&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-003B57?style=flat-square)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Spring](https://img.shields.io/badge/Spring-6DB33F?style=flat-square&logo=spring&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)

Django · Express.js · REST APIs · Microservices · Event-driven architecture

**Data Engineering & Distributed Systems**

![NiFi](https://img.shields.io/badge/Apache_NiFi-728E9B?style=flat-square&logo=apachenifi&logoColor=white)
![Airflow](https://img.shields.io/badge/Apache_Airflow-017CEE?style=flat-square&logo=apacheairflow&logoColor=white)
![Kafka](https://img.shields.io/badge/Apache_Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white)
![Elasticsearch](https://img.shields.io/badge/Elasticsearch-005571?style=flat-square&logo=elasticsearch&logoColor=white)
![Logstash](https://img.shields.io/badge/Logstash-FEC514?style=flat-square&logo=logstash&logoColor=black)
![Kibana](https://img.shields.io/badge/Kibana-E8478B?style=flat-square&logo=kibana&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)

**ELK Stack** · StarRocks · Apache Iceberg · OIC · Supabase · Concurrency · Fault tolerance · Idempotency

**AI & Agentic Systems**

![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![RAG](https://img.shields.io/badge/RAG-5B21B6?style=flat-square)
![MCP](https://img.shields.io/badge/MCP-2563EB?style=flat-square)
![Multi-agent](https://img.shields.io/badge/Multi--Agent_Systems-6A0DAD?style=flat-square)
![Gemini](https://img.shields.io/badge/Gemini-4285F4?style=flat-square&logo=googlegemini&logoColor=white)

Google ADK · Llama · LLM integration · Claude Code · ChatGPT

**Cloud, Full Stack & Engineering Tools**

![AWS](https://img.shields.io/badge/AWS-FF9900?style=flat-square)
![OCI](https://img.shields.io/badge/Oracle_Cloud-F80000?style=flat-square)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)

Cloudflare · Maven · JUnit · pytest · CI · WSL · Regression testing

</details>

---

## 📌 Featured Projects

<table>
  <tr>
    <td width="50%" valign="top">
      <sub>01 / MULTI-AGENT AI</sub>
      <h3><a href="https://github.com/Paridhi1112/MAARS-Enterprise">MAARS Enterprise</a></h3>
      Four specialized research agents, human-reviewed planning, real-time streaming and persistent storage.
      <p><sub>Next.js · FastAPI · LangChain · Gemini · PostgreSQL · Jan–Aug 2026</sub></p>
    </td>
    <td width="50%" valign="top">
      <sub>02 / AGENT ORCHESTRATION</sub>
      <h3><a href="https://github.com/Paridhi1112/claimarmor-ai">ClaimArmor AI</a></h3>
      Agent orchestration with sandboxed read-only MCP tools and human-in-the-loop approval.
      <p><sub>Python · Google ADK · Gemini · MCP</sub></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <sub>03 / DEVELOPER PRODUCTIVITY</sub>
      <h3><a href="https://github.com/Paridhi1112/oic-iar-to-mermaid">OIC-to-Mermaid</a></h3>
      Integration metadata analysis, architecture visualization and documentation using a deterministic parser with optional LLM generation.
      <p><sub>TypeScript · OIC</sub></p>
    </td>
    <td width="50%" valign="top">
      <sub>EXPLORE MORE</sub>
      <h3><a href="https://paridhi-goyal-portfolio.vercel.app/">Portfolio</a></h3>
      Detailed project showcases and professional background.
      <p><a href="https://github.com/Paridhi1112?tab=repositories">Browse all repositories →</a></p>
    </td>
  </tr>
</table>


## 🎓 Education

**Rensselaer Polytechnic Institute** — M.S. Information Technology (Data Science & Analytics)  
Aug 2025 – May 2026 · **3.93/4.0 GPA** · Beta Gamma Sigma Honors

## 📊 Coding & Community Activity

<p align="center"><strong>CODE → CONTRIBUTE → LEARN → REPEAT</strong></p>

### 🐍 Level 01 · Contribution snake

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Paridhi1112/Paridhi1112/output/snake.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Paridhi1112/Paridhi1112/output/snake-light.svg" />
  <img src="https://raw.githubusercontent.com/Paridhi1112/Paridhi1112/output/snake.svg" alt="Animated snake traversing my GitHub contribution graph" width="100%" />
</picture>

<details>
<summary><strong>👾 Unlock bonus levels · Pac-Man + Galaga</strong></summary>

### 👻 Level 02 · Chase the commits

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Paridhi1112/Paridhi1112/output/pacman-contribution-graph-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Paridhi1112/Paridhi1112/output/pacman-contribution-graph.svg" />
  <img src="https://raw.githubusercontent.com/Paridhi1112/Paridhi1112/output/pacman-contribution-graph.svg" alt="Pac-Man and ghosts on my GitHub contribution grid" width="100%" />
</picture>

### 🚀 Level 03 · Galactic contributions

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Paridhi1112/Paridhi1112/output/galaga-contribution-graph-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Paridhi1112/Paridhi1112/output/galaga-contribution-graph.svg" />
  <img src="https://raw.githubusercontent.com/Paridhi1112/Paridhi1112/output/galaga-contribution-graph.svg" alt="Galaga-style spaceship traversing my GitHub contribution grid" width="100%" />
</picture>

</details>

<p align="center"><sub>Generated from my GitHub contributions using <a href="https://github.com/Platane/snk">snk</a> and <a href="https://github.com/abozanona/pacman-contribution-graph">Arcade Contribution Graph</a> · <a href="https://github.com/Paridhi1112/Paridhi1112/actions/workflows/snake.yml">Animation workflow</a></sub></p>

### Problem solving

<div align="center">

<a href="https://leetcode.com/u/Paridhi11/">
  <img src="https://leetcard.jacoblin.cool/Paridhi11?theme=dark&font=Poppins&ext=heatmap" alt="LeetCode progress" width="420"/>
</a>

**[GitHub contribution history](https://github.com/Paridhi1112?tab=overview) · [Upstream pull requests](https://github.com/search?q=is%3Apr+author%3AParidhi1112+-user%3AParidhi1112&type=pullrequests)**

</div>

---

<div align="center">

**Let's connect!** I'm open to software engineering opportunities, technical conversations and open-source collaboration.

[Portfolio](https://paridhi-goyal-portfolio.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/paridhigoyal11/) · [Email](mailto:paridhi.goyal1112@gmail.com) · [LeetCode](https://leetcode.com/u/Paridhi11/)

*Keep learning. Build thoughtfully. Give back to the community.*

</div>
