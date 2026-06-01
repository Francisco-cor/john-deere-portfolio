# Francisco Cordero Agüero

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Francisco_Cordero-0077B5?style=flat&logo=linkedin)](https://www.linkedin.com/in/francisco-cordero-aguero-814446276)
[![GitHub](https://img.shields.io/badge/GitHub-Francisco--cor-181717?style=flat&logo=github)](https://github.com/Francisco-cor)
[![Email](https://img.shields.io/badge/Email-francisco.cor.ag@gmail.com-D14836?style=flat&logo=gmail&logoColor=white)](mailto:francisco.cor.ag@gmail.com)
[![Location](https://img.shields.io/badge/Location-Torreón,_México-4CAF50?style=flat&logo=googlemaps&logoColor=white)](https://maps.google.com/?q=Torreon,Mexico)

**Full-Stack Software Engineer — Node.js · TypeScript · AWS · Manufacturing**

Mechatronics engineer turned software developer. I build event-driven backend systems, CI/CD pipelines, and real-time dashboards — with hands-on experience deploying containerized workloads to production environments in manufacturing and B2B logistics.

Currently available for new opportunities. Open to remote or relocation.

---

## Experience

**Full Stack Developer** — [GEBESA](https://www.gebesa.com/) · *Jun – Oct 2025 · Contract*
> B2B furniture manufacturer, Gómez Palacio — US dealer network

- Shipped a **B2B Order Management Portal** (React + Strapi + Docker) for US dealers: real-time inventory, logistics tracking, and order status across distribution channels.
- Cut **API latency by 80%** and **operational costs by 20%** via async processing and caching (FastAPI).
- Built automation pipelines for government contract data — compliance reporting with zero manual review.
- Delivered an internal AI assistant for employee support, integrating LLM APIs into enterprise workflows.

**Software Developer & IT Engineer** — SSEL – Soldadura Especializada · *Feb 2024 – Jan 2025*
> Industrial welding manufacturer, Torreón

- Automated PostgreSQL backups and manufacturing inventory reporting (Python/Bash/Linux), eliminating **20+ hrs/month** of manual operations.
- Managed on-premise PostgreSQL via Docker with data persistence and recovery protocols for industrial-grade uptime.

---

## Projects

### [Event-Driven Inventory ERP](https://github.com/Francisco-cor/Inventory_ERP_BullMQ)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat&logo=node.js&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat&logo=redis&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=flat&logo=react&logoColor=black)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)

Microservices ERP for inventory management with production-grade reliability patterns.

- Independent PostgreSQL database per service with the **Saga pattern** for eventual consistency across product, order, and stock domains.
- Real-time React observability dashboard via **Server-Sent Events**, distributed SLA monitoring, Dead Letter Queues (DLQ), and idempotency guarantees.
- End-to-end traceability via Correlation IDs. Validated with E2E tests and fully containerized with Docker Compose.

---

### [CI/CD Pipeline & Infrastructure as Code](https://github.com/Francisco-cor/Pipeline_CI-CD_IaC)
![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=flat&logo=terraform&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat&logo=githubactions&logoColor=white)
![AWS](https://img.shields.io/badge/AWS_ECS_Fargate-FF9900?style=flat&logo=amazonaws&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)

Production-ready automated deployment pipeline for Node.js microservices on AWS.

- Lint → test → Docker build → deploy to **AWS ECS Fargate** via GitHub Actions with **OIDC authentication** (zero long-lived credentials).
- Nginx sidecar proxy, secrets via **AWS Secrets Manager**, and automatic rollbacks through deployment circuit breakers.

---

### [Real-Time Manufacturing Dashboard](https://github.com/Francisco-cor/manufacturing-dashboard)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat&logo=node.js&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=flat&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![WebSocket](https://img.shields.io/badge/WebSocket-010101?style=flat&logo=socketdotio)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)

Full-stack monitoring app for factory-floor production metrics.

- Live production metrics via **WebSockets** with a REST API for historical alert data.
- Responsive React + Vite + TypeScript frontend optimized for industrial display environments.
- Containerized with Docker Compose for consistent deployment.

---

### [High-Throughput Telemetry Ingestion API](https://github.com/Francisco-cor/telemetry-api)
![.NET](https://img.shields.io/badge/.NET_8-512BD4?style=flat&logo=dotnet&logoColor=white)
![Oracle](https://img.shields.io/badge/Oracle-F80000?style=flat&logo=oracle&logoColor=white)
![AWS](https://img.shields.io/badge/AWS_ECS_Fargate-FF9900?style=flat&logo=amazonaws&logoColor=white)

Minimal API designed for massive event ingestion at scale.

- Keyset pagination, rate limiting, structured JSON logging (Serilog), and Correlation ID tracing.
- Full CI/CD: xUnit → Docker versioning → automated deploy to ECS Fargate via GitHub Actions.

---

## Technical Skills

| Area | Stack |
|---|---|
| **Backend** | Node.js, TypeScript, Express, NestJS · Python (FastAPI) · C# (.NET 8) |
| **Frontend** | React, TypeScript, Vite · Next.js, Astro |
| **Cloud & DevOps** | AWS (ECS Fargate, S3, Secrets Manager, CloudWatch) · Docker · Terraform · GitHub Actions |
| **Databases** | PostgreSQL · Oracle · Redis · Supabase |
| **Architecture** | Microservices · Event-Driven (BullMQ/Saga) · REST · WebSocket · SSE · gRPC |
| **Practices** | TDD (Jest, xUnit) · Agile/Scrum · Observability (Structured Logs, Correlation IDs, SLIs) |
| **Languages** | English (C1) · Spanish (Native) |

---

## Education

**B.Eng. Mechatronics & Process Control Systems**
Universidad La Salle Laguna, Durango · 2020–2024

**Thesis:** Machine Vision System for PPE Detection — real-time computer vision model for industrial safety compliance monitoring on the factory floor.

---

## Documents

| | |
|---|---|
| [Curriculum Vitae](./CV_Francisco_Cordero.pdf) | Full work history and technical background |
| [Cover Letter](./Cover_Letter.pdf) | Application for Software Engineer SG6 — John Deere |

---

## Contact

- **Email:** [francisco.cor.ag@gmail.com](mailto:francisco.cor.ag@gmail.com)
- **Phone:** +52 871 409 3476
- **Location:** Torreón, Coahuila, México
- **LinkedIn:** [Francisco Cordero Aguero](https://www.linkedin.com/in/francisco-cordero-aguero-814446276)
- **GitHub:** [@Francisco-cor](https://github.com/Francisco-cor)
