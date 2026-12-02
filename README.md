<p align="center">
  <img src="https://raw.githubusercontent.com/TurkishKEBAB/TurkishKEBAB/main/assets/hero.svg" alt="Yiğit Okur — enterprise backend, cloud and devops, quality automation" width="100%">
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/yi%C4%9Fit-okur-050b5b278"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:yigitokur@ieee.org"><img src="https://img.shields.io/badge/Email-0099CC?style=for-the-badge&logo=maildotru&logoColor=white" alt="Email"></a>
  <a href="https://yigitokur.me"><img src="https://img.shields.io/badge/Portfolio-1F2328?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Portfolio"></a>
  <a href="https://raw.githubusercontent.com/TurkishKEBAB/cv.pdf/main/Yigit_Okur_CV_v8.pdf"><img src="https://img.shields.io/badge/R%C3%A9sum%C3%A9-96660A?style=for-the-badge&logo=readdotcv&logoColor=white" alt="Résumé"></a>
</p>

```console
$ whoami --verbose

Yiğit Okur — fourth-year Software Engineering student, Işık University (2023–2027)

I work on the parts other services depend on: service contracts, resilience,
containerization, and tests that fail before users do. Java and Spring Boot
on the enterprise side; Python and FastAPI when I own the service end to end.

Two enterprise internships so far — NETAŞ (Spring Cloud microservices,
KKTC E-Nüfus) and BGTS (7-service FastAPI platform, CaseForge).
```

<p align="center">
  <img src="https://raw.githubusercontent.com/TurkishKEBAB/TurkishKEBAB/main/assets/signal.svg" alt="240 live HTTP contract tests across 7 services at BGTS; about 1,000 students on IşıkSchedule; 35+ technical events delivered at IEEE; ₺165K TÜBİTAK grant for the Sarkan UAV" width="100%">
</p>

---

## Stack

```console
$ stack --list --by-layer

languages    Java · Python · C# · C++ · TypeScript · JavaScript · SQL · R
backend      Spring Boot · Spring Cloud Config · Zuul · Hibernate/JPA · FastAPI · Pydantic · Celery
frontend     React · Next.js · Vue · Streamlit · Electron · Tailwind
data         PostgreSQL · Redis · ElasticSearch · Kibana · RabbitMQ · SQLite
platform     Docker (multi-stage) · Nginx · Linux · Kubernetes & AWS (EC2/S3) — learning
delivery     GitHub Actions · GitLab · Azure DevOps · SonarQube · CodeQL · Maven · Gradle
quality      JUnit · pytest · Vitest · Playwright · contract testing · fault injection
resilience   retry & backoff · circuit breakers · idempotency keys · correlation IDs · OpenAPI
```

<p align="center">
  <img src="https://skillicons.dev/icons?i=java,spring,python,fastapi,cs,cpp,ts,js&perline=8" alt="Languages and frameworks">
  <br>
  <img src="https://skillicons.dev/icons?i=docker,nginx,kubernetes,aws,postgres,redis,elasticsearch,rabbitmq,linux&perline=9" alt="Platform and data">
  <br>
  <img src="https://skillicons.dev/icons?i=git,githubactions,gitlab,azure,sonarqube,maven,gradle,idea,vscode&perline=9" alt="Delivery and tooling">
</p>

---

## Recent work

```console
$ git log --oneline --author="Yiğit" -- internships/
```

**BGTS Teknoloji — Software Engineering Intern** &nbsp;`Aug 2026 – Sep 2026`
CaseForge: 7 FastAPI microservices that turn project close-out PDFs into source-verified
case studies in EN/DE/TR. Took over the Generator and Verifier services mid-project and:

- moved the Reader → Vault → Generator → Verifier → Publisher flow from local JSON files to
  **service-to-service HTTP**, with correlation IDs and a **fail-closed publish gate**
- built a **240-case live HTTP contract suite** that runs all 7 services as real processes
  with fault injection — it surfaced 15 boundary defects, 7 of which I fixed
- added **retry with backoff** (idempotent calls only) and a **per-host circuit breaker**,
  plus a **multi-stage Dockerfile** serving the React build from non-root Nginx

**NETAŞ — Software Engineering Intern** &nbsp;`Jan 2026 – Feb 2026`
KKTC E-Nüfus, a Spring Cloud microservices estate. Found a **UTC vs UTC+3 config mismatch**
the client had missed and proved it with 600+ lines of tests; cut autocomplete query time
by **~40%** with filtered backend lookups and Turkish-locale matching.

---

## Selected work

```console
$ ls -1 projects/
```

**[Agentic IDE](https://github.com/TurkishKEBAB/Agentic-Ide)** — graduation thesis, now in active
development. A safety-oriented AI coding editor where the agent works in a
**plan → diff → approval → rollback** loop. The Electron + Monaco shell sits behind a hardened
main-process workspace boundary (guarded IPC, strict CSP, protected files, atomic saves), and
the repo ships with CodeQL, Gitleaks, OpenSSF Scorecard, Dependabot and Playwright E2E from day one.

**[IşıkSchedule](https://github.com/TurkishKEBAB/isikschedule-web)** — a constraint-aware course
scheduling platform used by **~1,000 students**, built as three repositories rather than one
application. **13 registered solvers** (GA, simulated annealing, tabu search, PSO, hybrid GA+SA)
enforce ECTS, conflict and prerequisite rules; **86.97% test coverage**, SonarQube gate passed.
&nbsp;&nbsp;`core` [engine](https://github.com/TurkishKEBAB/isikschedule-core) ·
`web` [interface](https://github.com/TurkishKEBAB/isikschedule-web) ·
`desktop` [client](https://github.com/TurkishKEBAB/isikschedule-desktop)

**[Portfolio Platform](https://github.com/TurkishKEBAB/Site)** — the FastAPI + Next.js system behind
[yigitokur.me](https://yigitokur.me), **live**: PostgreSQL and Redis, JWT auth with refresh
rotation, bilingual content, and a CI pipeline with coverage and SonarCloud gates —
every security hotspot resolved before launch.

<p align="center">
  <a href="https://github.com/TurkishKEBAB/Agentic-Ide"><img src="https://github-readme-stats-fast.vercel.app/api/pin/?username=TurkishKEBAB&repo=Agentic-Ide&hide_border=true&bg_color=00000000&title_color=0099cc&text_color=737b86&icon_color=0099cc" alt="Agentic-Ide"></a>
  <a href="https://github.com/TurkishKEBAB/isikschedule-core"><img src="https://github-readme-stats-fast.vercel.app/api/pin/?username=TurkishKEBAB&repo=isikschedule-core&hide_border=true&bg_color=00000000&title_color=0099cc&text_color=737b86&icon_color=0099cc" alt="isikschedule-core"></a>
</p>
<p align="center">
  <a href="https://github.com/TurkishKEBAB/isikschedule-web"><img src="https://github-readme-stats-fast.vercel.app/api/pin/?username=TurkishKEBAB&repo=isikschedule-web&hide_border=true&bg_color=00000000&title_color=0099cc&text_color=737b86&icon_color=0099cc" alt="isikschedule-web"></a>
  <a href="https://github.com/TurkishKEBAB/isikschedule-desktop"><img src="https://github-readme-stats-fast.vercel.app/api/pin/?username=TurkishKEBAB&repo=isikschedule-desktop&hide_border=true&bg_color=00000000&title_color=0099cc&text_color=737b86&icon_color=0099cc" alt="isikschedule-desktop"></a>
</p>
<p align="center">
  <a href="https://github.com/TurkishKEBAB/Site"><img src="https://github-readme-stats-fast.vercel.app/api/pin/?username=TurkishKEBAB&repo=Site&hide_border=true&bg_color=00000000&title_color=0099cc&text_color=737b86&icon_color=0099cc" alt="Site"></a>
</p>

---

## Weekly coding stats

```console
$ wakatime --summary
```

<p align="center">
  <img src="https://wakatime.com/share/@YigitOkur/55dfb1af-d534-472e-883e-b7e5130c2278.svg" width="49%" alt="WakaTime languages">
  <img src="https://wakatime.com/share/@YigitOkur/a2cfc19f-3f33-474f-a36c-02a488c76701.svg" width="49%" alt="WakaTime editors">
</p>

---

## GitHub activity

<p align="center">
  <img src="https://github-readme-stats-fast.vercel.app/api?username=TurkishKEBAB&show_icons=true&rank_icon=percentile&hide_border=true&bg_color=00000000&title_color=0099cc&text_color=737b86&icon_color=0099cc" height="165" alt="GitHub statistics">
  <img src="https://streak-stats.demolab.com?user=TurkishKEBAB&hide_border=true&background=00000000&ring=0099cc&fire=96660a&currStreakLabel=0099cc&sideLabels=737b86&dates=737b86&stroke=737b86&sideNums=737b86&currStreakNum=737b86" height="165" alt="Contribution streak">
</p>

<p align="center">
  <img src="https://github-readme-stats-fast.vercel.app/api/top-langs/?username=TurkishKEBAB&layout=compact&hide_border=true&bg_color=00000000&title_color=0099cc&text_color=737b86&langs_count=10" height="180" alt="Most used languages">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=TurkishKEBAB&theme=github_dark">
    <img src="https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=TurkishKEBAB&theme=github" height="180" alt="Most committed languages">
  </picture>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=TurkishKEBAB&theme=github_dark">
    <img src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=TurkishKEBAB&theme=github" height="180" alt="Repositories per language">
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-profile-summary-cards.vercel.app/api/cards/productive-time?username=TurkishKEBAB&theme=github_dark&utcOffset=3">
    <img src="https://github-profile-summary-cards.vercel.app/api/cards/productive-time?username=TurkishKEBAB&theme=github&utcOffset=3" height="180" alt="Productive time of day">
  </picture>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=TurkishKEBAB&theme=github_dark">
    <img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=TurkishKEBAB&theme=github" alt="Profile details">
  </picture>
</p>

<p align="center">
  <img src="https://github-readme-activity-graph.vercel.app/graph?username=TurkishKEBAB&bg_color=00000000&hide_border=true&radius=8&color=737b86&line=0099cc&point=96660a" alt="Contribution activity">
</p>

<sub>These figures cover public repositories and commit attribution on GitHub only.</sub>

---

## Currently

```console
$ status

building    Agentic IDE — thesis prototype, approval-gated agent loop
focus       service contracts, resilience patterns, cloud & delivery automation
learning    Kubernetes · AWS · Terraform
teaching    student assistant, CSE department — OOP lab supervision
research    AdaLab, Academic Data Analytics Lab — AI and data analytics support
leading     IEEE Işık Student Branch — Vice President
```

---

## Looking for

```console
$ cat looking-for.txt

Part-time or junior roles — and long-term or voluntary internships — where I
can own backend services, build cloud infrastructure, or harden delivery
pipelines. Somewhere with a rigorous code review culture and senior engineers
worth learning from.

roles         backend (Java/Spring · Python/FastAPI) · platform · DevOps · QA automation
location      İstanbul, Türkiye · remote · hybrid · on-site
availability  part-time during term · full-time over the summer
```

<p align="center">
  <a href="mailto:yigitokur@ieee.org"><img src="https://img.shields.io/badge/Get_in_touch-0099CC?style=for-the-badge&logo=minutemailer&logoColor=white" alt="Get in touch"></a>
  <a href="https://raw.githubusercontent.com/TurkishKEBAB/cv.pdf/main/Yigit_Okur_CV_v8.pdf"><img src="https://img.shields.io/badge/Download_r%C3%A9sum%C3%A9-96660A?style=for-the-badge&logo=readdotcv&logoColor=white" alt="Download résumé"></a>
</p>

---

<details>
<summary><b>Journey</b> — from a middle-school Java classroom to production systems</summary>

<br>

My first formal engineering education was **Core Java at C ve Sistem Programcıları
Derneği**, in middle school. Robotics came next: I competed with **FRC Team 7840
EMONER** and reached the **Houston World Championship Finals in 2019**, which is
where I learned what a deadline and a shared codebase actually feel like.

University turned that into structure — object-oriented design, then distributed
systems, then the delivery pipelines that keep them honest. Two internships later,
the lesson is the same one I keep relearning: a feature working in its own module
is not enough; the real work is the boundaries services trust each other across.

Outside engineering, I take singing lessons. It uses a completely different part
of my head, and I think that is the point.

</details>

<details>
<summary><b>Experience</b> — BGTS, NETAŞ, AdaLab, Işık CSE, Arch of Sigma, IEEE, Sarkan UAV</summary>

<br>

### BGTS Teknoloji ve Yazılım A.Ş. — Software Engineering Intern
`Aug 2026 – Sep 2026` · İTÜ ARI Teknokent

Owned the Generator and Verifier services of **CaseForge**, a 7-service FastAPI
platform. Closed a trust-boundary gap so the Verifier reads source records only from
the Vault system of record, migrated the end-to-end flow to service-to-service HTTP,
built a 240-case live contract suite with fault injection, added retry and circuit
breaking to the shared client, wrote a multi-stage Docker + Nginx image, and
documented the APIs in OpenAPI with a schema-drift check. 4 PRs authored, merge
conflicts resolved on 7 teammate PRs after the architecture change.

### NETAŞ Telekomünikasyon A.Ş. — Software Engineering Intern
`Jan 2026 – Feb 2026`

Contributed to the **KKTC E-Nüfus** programme inside a Spring Cloud Config + Zuul
microservices estate (Redis, RabbitMQ, PostgreSQL, ELK). Found and proved a v1/v2
timezone mismatch with 600+ lines of tests, optimized JSF/PrimeFaces autocomplete
by ~40%, and built date-aware address resolution and Vue.js i18n features.
4 Jira tickets delivered through GitLab merge requests and code review.

### AdaLab, Academic Data Analytics Lab — Research Assistant
`Dec 2025 – Present`

Supporting faculty AI and data analytics research with data processing pipelines
and algorithm evaluation.

### Işık University, CSE Department — Student Assistant
`Feb 2024 – Present`

Mentoring students in OOP lab sessions and reviewing their code for clean-code and
design fundamentals.

### Arch of Sigma — Project Management Intern (Remote)
`Nov 2025 – Jan 2026`

Tracked deliverables, milestones and technical documentation for architecture and
engineering projects across Türkiye and the Balkans; picked up SketchUp and Rhino 3D
to work with the design team.

### IEEE Işık Student Branch — Vice President & Project Coordinator
`Nov 2025 – Present`

Delivered **35+ technical events** — workshops, hackathons, industry talks — reaching
**1,100+ students**. Initiated and organized a campus seminar by **Dropbox CTO
Ali Daşdan** (Apr 2026) with the Faculty of Engineering and Natural Sciences. Earlier:
lead organizer of the national **IEEEXtreme'24 Programming Camp** and organization
committee member of **SIU 2025**.

### Sarkan UAV (Teknofest) — Software Team Lead & Project Coordinator
`May 2024 – May 2025`

Ranked **3rd of 700+ projects** in preliminary evaluation. Secured and managed a
**₺165,000 TÜBİTAK grant** plus Savronik sponsorship, for a total budget of roughly
₺200,000. Led software for telemetry systems and anti-jamming control algorithms in
Python.

</details>

<details>
<summary><b>Achievements, certifications &amp; memberships</b></summary>

<br>

- **Dropbox CTO Ali Daşdan on campus** — initiated and organized the seminar, Apr 2026
- **TÜBİTAK grant recipient** — ₺165,000 plus corporate sponsors, Sarkan UAV defense project
- **Teknofest** — 3rd of 700+ projects in preliminary evaluation
- **FRC Houston World Championship Finalist**, 2019 — Team 7840 EMONER
- **IEEEXtreme'24 Camp Lead Organizer** — national programming bootcamp hosted at Işık University
- **SIU 2025 Conference Committee** — IEEE signal processing and communications conference

**Certifications** — Linux for Cloud & DevOps Engineers · Master System Design & Software
Architecture · Complete Networking Fundamentals (CCNA prep) · DevSecOps · Miuul AI & Machine
Learning Bootcamp · TalentCoders TechCamp · Java Programming, C ve Sistem Programcıları
Derneği · Cambridge C1 English

**Memberships** — TMMOB Chamber of Computer Engineers (BMO), young member · IEEE CS, AESS,
EMBS, RAS · Türkiye Java Community

</details>

<details>
<summary><b>Quotes I keep coming back to</b></summary>

<br>

> Programs must be written for people to read, and only incidentally for machines to execute.
> — Harold Abelson &amp; Gerald Sussman

> Simplicity is prerequisite for reliability.
> — Edsger W. Dijkstra

> Hayatta en hakiki mürşit ilimdir, fendir.
> — Mustafa Kemal Atatürk

</details>

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=TurkishKEBAB&label=Profile%20views&color=0099cc&style=flat" alt="Profile views">
</p>
