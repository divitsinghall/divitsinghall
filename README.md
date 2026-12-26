<div align="center">

# Divit Singhal

### Software Engineer, Backend and Infrastructure

2x SDE Intern at Amazon | OpenTelemetry contributor | Computing Science (AI) at the University of Alberta

**Graduating May 2027. Open to full-time backend, infrastructure and AI engineering roles.**

[![Portfolio](https://img.shields.io/badge/Portfolio-1D4ED8?style=for-the-badge&logo=vercel&logoColor=white)](https://portfolio-website-phi-red.vercel.app)
[![Resume](https://img.shields.io/badge/Resume-1D4ED8?style=for-the-badge)](https://portfolio-website-phi-red.vercel.app/Divit_Singhal_Resume.pdf)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-1D4ED8?style=for-the-badge)](https://linkedin.com/in/divit-singhal)
[![Email](https://img.shields.io/badge/Email-1D4ED8?style=for-the-badge&logo=gmail&logoColor=white)](mailto:divitsinghal2004@gmail.com)

</div>

---

## Results from two Amazon internships

<div align="center">

| 50%+ | 44% | 42% | 30x |
| :---: | :---: | :---: | :---: |
| lower build-time latency | faster p95 incident triage | lower MTTR | less redundant parsing |
| Java agent used by 11,000+ services | 25 min down to 14 min | across 9,000+ microservices | across 30+ plugins |

</div>

## Tech stack

| Area | Technologies |
| :--- | :--- |
| **Languages** | ![Java](https://img.shields.io/badge/Java-ED8B00?style=flat&logo=openjdk&logoColor=white) ![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black) ![Go](https://img.shields.io/badge/Go-00ADD8?style=flat&logo=go&logoColor=white) ![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat) ![Rust](https://img.shields.io/badge/Rust-B7410E?style=flat&logo=rust&logoColor=white) ![C#](https://img.shields.io/badge/C%23-239120?style=flat) ![Ruby](https://img.shields.io/badge/Ruby-CC342D?style=flat&logo=ruby&logoColor=white) |
| **Backend and web** | ![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat&logo=nodedotjs&logoColor=white) ![Django](https://img.shields.io/badge/Django-092E20?style=flat&logo=django&logoColor=white) ![Rails](https://img.shields.io/badge/Rails-D30001?style=flat&logo=rubyonrails&logoColor=white) ![.NET](https://img.shields.io/badge/.NET-512BD4?style=flat&logo=dotnet&logoColor=white) ![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat&logo=springboot&logoColor=white) ![gRPC](https://img.shields.io/badge/gRPC-244C5A?style=flat) ![React](https://img.shields.io/badge/React-20232A?style=flat&logo=react&logoColor=61DAFB) ![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat&logo=nextdotjs&logoColor=white) |
| **Data and cloud** | ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white) ![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat&logo=redis&logoColor=white) ![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat) ![AWS CDK](https://img.shields.io/badge/AWS_CDK-232F3E?style=flat) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat&logo=githubactions&logoColor=white) ![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat&logo=linux&logoColor=black) ![OpenTelemetry](https://img.shields.io/badge/OpenTelemetry-425CC7?style=flat&logo=opentelemetry&logoColor=white) |
| **AI and ML** | ![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat&logo=pytorch&logoColor=white) ![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat&logo=tensorflow&logoColor=white) ![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat&logo=scikit-learn&logoColor=white) ![Model Context Protocol](https://img.shields.io/badge/Model_Context_Protocol-000000?style=flat&logo=modelcontextprotocol&logoColor=white) |

## Featured project: [Vortex](https://github.com/divitsinghall/Vortex)

A serverless function runner. You upload JavaScript, it runs in its own V8 isolate, and the logs stream to your browser live.

### How a function runs

| Step | Component | What happens |
| :---: | :--- | :--- |
| 1 | ![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat&logo=nextdotjs&logoColor=white) | You submit JavaScript from the dashboard |
| 2 | ![Go](https://img.shields.io/badge/Go-00ADD8?style=flat&logo=go&logoColor=white) | The API saves the code in MinIO, then uses one of 10 worker slots to run it |
| 3 | ![Rust](https://img.shields.io/badge/Rust-B7410E?style=flat&logo=rust&logoColor=white) | The runtime runs the code in its own V8 isolate |
| 4 | ![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat&logo=redis&logoColor=white) | Each log line is published over Pub/Sub |
| 5 | ![Go](https://img.shields.io/badge/Go-00ADD8?style=flat&logo=go&logoColor=white) | The API sends the logs back to your browser over a WebSocket |

When all 10 slots are busy it returns a 503, and functions that run past 5 seconds are stopped with a 504.

## More projects

| Project | What it does | Built with |
| :--- | :--- | :--- |
| [**Notion MCP Server**](https://github.com/divitsinghall/notion-mcp-server) | Lets AI clients like Claude Desktop search, read, create and query Notion content | TypeScript, Node.js, MCP SDK |
| [**Titan Orchestrator**](https://github.com/divitsinghall/TitanOrchestrator) | Proof-of-concept scheduler that sends jobs to workers over two-way gRPC streams | C#, .NET 10, Redis, AWS CDK |
| [**FlashBurst**](https://github.com/divitsinghall/FlashBurst) | Flash-sale checkout that prevents overselling with one atomic Redis Lua script | Rails, Redis, Sidekiq, PostgreSQL |

## Open source

[![OpenTelemetry PR](https://img.shields.io/badge/OpenTelemetry-Merged_PR_%2317559-1D4ED8?style=for-the-badge&logo=opentelemetry&logoColor=white)](https://github.com/open-telemetry/opentelemetry-java-instrumentation/pull/17559)

Fixed a possible NullPointerException in the Undertow server instrumentation of **OpenTelemetry Java** (CNCF) and added a unit test.

## Experience

**Software Development Engineer Intern** @ Amazon | `May 2026 to Aug 2026`
- Built a pre-filter that rules out 85% of candidate classes before the expensive type checks, cutting build-time latency 50%+.
- Added a multi-tier cache that reduced redundant parsing 30x per evaluation.

**Software Development Engineer Intern** @ Amazon | `May 2025 to Aug 2025`
- Built an internal Python diagnostics platform that combines telemetry with incident history.
- Automated 200+ daily pre-release health checks in CI/CD, lowering production incidents roughly 30%.

**AI Capstone Research** @ University of Alberta, CMPUT 469 | `Jan 2025 to Apr 2025`
- Worked in a student team with a domain expert to find rare rodent calls in about 47,000 field recordings, using semi-supervised learning and CNNs.
- Did much of the data cleaning and preprocessing.

## Coursework

| Area | Courses |
| :--- | :--- |
| **AI and ML** | Introduction to AI, Basics of Machine Learning, Machine Learning II, Reinforcement Learning, Visual Recognition, Search and Planning in AI, Ethics of Data Science and AI, AI Capstone |
| **Algorithms and games** | Algorithms I, Games Puzzles and Algorithms, Search Knowledge and Simulations |
| **Software engineering** | Practical Programming Methodology, Introduction to Software Engineering, Software Process and Product Management, Software Quality, Web Applications and Architecture |
| **Data** | File and Database Management, Scalable Data-Intensive Analytics (Winter 2027) |
| **Math and statistics** | Linear Algebra I and II, Calculus, Formal Systems and Logic, Applied Statistics I and II |

## Certifications

[![AWS Solutions Architect Associate](https://img.shields.io/badge/AWS-Solutions_Architect_Associate-FF9900?style=for-the-badge&labelColor=232F3E)](https://www.credly.com/badges/46643584-ce6c-413b-8767-d5e92f8bd189/public_url)
[![AWS Cloud Practitioner](https://img.shields.io/badge/AWS-Cloud_Practitioner-FF9900?style=for-the-badge&labelColor=232F3E)](https://www.credly.com/badges/db2e02de-cbb9-49cf-ada3-6b6b6fede3de/public_url)
