---
framework_version: 1.1.3
---

# Candidate Profile

<!-- SETUP: This file is populated by running /setup -->
<!-- After running /setup, all sections will be filled with your actual information -->

## Identity
- **Name:** Nicolas Martins
- **Location:** Curitiba, Paraná, Brasil
- **Phone:** +55 41 99718-5757
- **Email:** nicolas.azul.job@gmail.com
- **LinkedIn:** https://www.linkedin.com/in/nicolas-h-martins
- **LinkedIn headline:** Back-end Software Engineer | C# / .NET, PHP (Symfony) & TypeScript | Modular Monoliths, DDD & Cloud Integrations
- **GitHub:** https://github.com/nichcm
- **Portfolio:** https://nichcm.github.io/
- **Status:** Employed (Back-end Software Engineer at BikeFácil; formal title: Desenvolvedor Back-end Pleno)
- **Constraints:** Based in Curitiba, Paraná, Brazil; current priority is fully remote roles (Brazil and worldwide); hybrid in Curitiba still welcome

### Languages
<!-- Every language you can work in professionally, with your honest level. Used by the
Language Gate in 04-job-evaluation.md and by job-scraper/search-queries.md's query-language
generation. Omit any language you don't actually work in - an undeclared language is treated as
a hard no, not a gap to smooth over. -->

| Language | Level | Notes |
|----------|-------|-------|
| Portuguese | Native | |
| English | B2 (upper-intermediate) | Good technical reading; reasonable conversation - prefer async/written-first cultures |

## Education

| Degree | Period | Institution | Key Topics |
|--------|--------|-------------|------------|
| Postgraduate Degree (Pós-graduação) in Software Architecture | Jun 2025 - May 2026 (completed) | FIAP | Software architecture, software engineering, architectural decision-making |
| Bachelor's in Computer Engineering | 2018 - 2022 | Universidade Positivo | Technology, electronics, software engineering |
| Industrial Mechanics Technician | 2014 - 2016 | FIEP - SESI - SENAI - IEL | Industrial mechanics, technical operations |

## Professional Experience

<!-- CV/LinkedIn titles follow the LinkedIn profile (updated Nov 2026). The formal
contract title is kept in parentheses for background checks and application forms. -->

### Back-end Software Engineer - BikeFácil (Apr 2026 - Present)
Curitiba, Paraná, Brasil (hybrid). Formal title: Desenvolvedor Back-end Pleno.
- Led the architectural modernization of a legacy/MVP platform into a maintainable Modular Monolith in C#/.NET, balancing delivery speed with strict domain boundaries.
- Architected the move from a tangled layered MVC codebase to Vertical Slice Architecture (VSA) and Domain-Driven Design (DDD), organizing autonomous modules around business capabilities rather than technical layers.
- Enforced strict Public/Internal namespace boundaries and decoupled cross-module communication through explicit, traceable messages using the Mediator pattern (MediatR).
- Designed multi-tenancy as a first-class cross-cutting concern, built into the domain model from day one.
- Built resilient cloud-to-hardware integrations with Azure IoT Central: remote device commands, asynchronous callbacks, shared-secret authentication, retry/timeout policies, and full audit logging.
- Delivered event-driven messaging services and evolved CI/CD pipelines to shorten feedback loops and stabilize production deployments.
- Introduced AI-assisted engineering workflows with Claude Code (agents and skills focused on code quality), using the localized context of VSA modules to speed up feature delivery and raise code review quality.
- Worked directly with stakeholders in technical discovery and task refinement, translating business constraints into architectural trade-offs and actionable sprint deliverables.

### Software Engineer (Full Stack, PHP/Symfony and Vue.js) - Intelia (Mar 2024 - Mar 2026)
Curitiba, Paraná, Brasil. Formal title: Desenvolvedor Full Stack.
- Designed, maintained, and evolved core back-end features and RESTful APIs with PHP and Symfony, focused on clean code and long-term maintainability.
- Optimized high-load MySQL queries, indexing strategies, and database schemas, directly reducing API response latency in production.
- Established automated testing practices (unit and integration suites) in sprint workflows, reducing production regressions and stabilizing release cycles.
- Rebuilt and standardized Vue.js interfaces aligned with the company's Design System, improving UI consistency and reducing front-end rework.
- Collaborated with product managers and designers on usability and system architecture decisions, recognized as key factors in delivery reliability.

### Software Engineer (Full Stack, .NET, React and Angular) - CodeByte (Jun 2022 - Feb 2024)
Curitiba, Paraná, Brasil. Formal title: Desenvolvedor Full Stack.
- Evolved and stabilized production C#/.NET REST APIs for multi-tenant web applications, refactoring legacy endpoints, improving error handling, and documenting architectural flows.
- Tuned critical SQL Server and PostgreSQL queries, including complex joins, stored procedures, and relational schemas, removing database bottlenecks.
- Built responsive front-end modules in React and Angular across concurrent client projects.
- Contributed to cross-team architecture reviews, helping standardize repository structure, coding conventions, and API contracts across engineering squads.

### Software Engineer (Full Stack, Internship) - CEKSoftware (Feb 2022 - Jun 2022)
Curitiba, Paraná, Brasil. Formal title: Desenvolvedor Full Stack.
- Built front-end web interfaces with Angular, TypeScript, Angular Material, and Tailwind CSS.
- Developed and maintained RESTful APIs with Node.js and .NET, integrated with PostgreSQL for schema migrations and query tuning.

### Auxiliar Administrativo - QuiteJá (Jul 2019 - Jul 2021)
Curitiba, Paraná, Brasil
- Responded to customer inquiries using digital tools and registered information in the company database.
- Provided friendly, professional customer support and timely feedback.
- Controlled internal equipment and access to maintain a secure work environment.

### Monitor - Guimaraes E Advogados Associados (Dec 2018 - Jun 2019)
Curitiba, Paraná, Brasil
- Monitored team calls and prepared strategic documents for collection activities.
- Created customer service manuals.

### Agente de Atendimento ao Cliente - BTCC Conexão Cliente (Dec 2017 - Jun 2018)
Curitiba e Região, Brasil
- Handled inbound phone sales and negotiations for cable TV, internet, landline, and mobile plans.

### Recepcionista - Art Papier (Feb 2017 - May 2017)
Pinhais, Paraná, Brasil
- Managed in-person and phone reception using PABX, checked systems, and controlled deliveries.

## Independent Projects
<!-- Projects outside of employment: freelance, open source, personal -->
- **Portfolio:** https://nichcm.github.io/ — Personal website showcasing projects and technical background.
- **Banking API (study project):** deposit, withdraw and transfer API without a relational database. PHP 8.4 + Slim 4, Clean Architecture, APCu in-memory storage with locking for atomic transfers, monetary values as integers, TDD with 85% minimum coverage enforced in CI, Docker + Nginx + PHP-FPM, GitHub Actions. Source: Nicolas's own LinkedIn post (about 6 months before Nov 2026); added by /apply, pending his confirmation.

## Technical Skills

### Programming & Frameworks
<!-- Ranked by professional experience: C#/.NET first (~4 years: CodeByte, CEKSoftware,
BikeFácil), PHP/Symfony second (2 years 1 month at Intelia). Present PHP as the second
main stack in CVs and cover letters, right after .NET. -->
- **C# / .NET** (advanced, main stack, ~4 years): ASP.NET Core, Web API, MediatR, legacy .NET maintenance, Entity Framework Core and JWT authentication (used professionally; confirmed by Nicolas on 2026-11-23; employer not specified, so do not tie to a company). OpenID Connect/OAuth2 full flows, Swagger/OpenAPI, Moq/Bogus not confirmed.
- **PHP 8+** (advanced, second main stack, 2+ years in production at Intelia): Symfony, Slim, web application development
- **JavaScript / TypeScript** (advanced): Node.js, Express, React, Vue.js, Angular (Angular Material), jQuery
- **HTML5 / CSS3** (intermediate): responsive layouts, Tailwind CSS, design systems
- **Python** (foundational): general scripting and tooling

### Architecture & Practices
- Modular Monolith
- Vertical Slice Architecture
- Domain-Driven Design (DDD)
- Clean Architecture
- SOLID principles (applied at Intelia and BikeFácil; confirmed by Nicolas on 2026-11-19)
- Event-Driven Architecture
- CQRS and the Mediator pattern (MediatR) (CQRS used in several jobs, including BikeFácil; confirmed by Nicolas on 2026-11-19)
- Hexagonal Architecture (Ports and Adapters): has hands-on experience and knows how it works (confirmed by Nicolas on 2026-11-19; employer/project not specified, so do not tie it to a company)
- Multi-tenancy (modeled in the domain)
- Microservices
- RESTful API design
- Agile / Scrum
- TDD, unit and integration testing (PHPUnit, xUnit)
- CI/CD pipelines (GitHub Actions)

### Cloud & Platforms
- Microsoft Azure (Azure IoT Central, backend integrations)
- Observability: Azure Monitor (BikeFácil; depth of use not yet detailed), Serilog (structured logging; do not attribute to a specific employer)
- AWS: has used EC2, S3, SQS and SNS to deploy personal projects (not in professional roles; confirmed by Nicolas on 2026-11-19). Lambda not confirmed.
- Kubernetes: learned in the FIAP postgraduate program (academic, not production; confirmed 2026-11-19)
- Docker, Nginx
- SonarQube: used for code quality analysis at every company he has worked at (confirmed by Nicolas on 2026-11-19)
- Git, GitHub, GitHub Actions

### Databases
- SQL Server
- PostgreSQL
- MySQL
- MongoDB (NoSQL): used at CEKSoftware (internship, 2022; confirmed by Nicolas on 2026-11-19). Redis, DynamoDB, Cassandra not confirmed.
- Query optimization, indexing strategies, stored procedures
- In-memory caching, concurrency control (atomic locking in financial flows; LinkedIn summary, role not specified)

### Tools & AI
- Claude Code and AI-assisted development workflows
- Message brokers and event-driven patterns
- RabbitMQ: used in a personal project (confirmed by Nicolas on 2026-11-19). Kafka not confirmed.
- Observability: Azure Monitor is the equivalent he has used for Grafana/Datadog/Dynatrace-style monitoring; no direct experience with those tools

## Certifications
- JavaScript: Conhecendo o Browser e padrões de projeto (Alura)
- jQuery: Domine a biblioteca mais popular do mercado - Partes 1 e 2 (Alura)
- HTML5 e CSS3 - Partes 1 e 2 (Alura)

## Publications
<!-- List peer-reviewed publications, if any -->
None.

## Awards
<!-- List notable awards, if any -->
None listed.

## References
- Available upon request.
