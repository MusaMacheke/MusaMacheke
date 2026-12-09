# MUSA MACHEKE
**Full-Stack Developer | Cloud-Native & AI Platform Engineering**

289 York Ave, Ferndale, Randburg, 2194  
+27 64 066 8708 | musamacheke.01@gmail.com  
[www.linkedin.com/in/musa-macheke-2abba2315](https://www.linkedin.com/in/musa-macheke-2abba2315)  
[https://github.com/MusaMacheke](https://github.com/MusaMacheke)

---

## PROFESSIONAL SUMMARY

Full-Stack Developer with 4+ years of professional experience building and supporting production applications across frontend, backend, API, database, and cloud layers. I have worked on multi-tenant business platforms, enterprise ERP modernisation, and AI/LLM infrastructure - always within Agile/DevOps teams where I owned scoped features from implementation through testing, review, and deployment. My core stack is TypeScript, Python, React/Next.js, Node.js, Java Spring Boot, and .NET Core, with strong PostgreSQL and SQL Server skills, Docker/Kubernetes, and Infrastructure-as-Code using Terraform and Bicep. I work comfortably with TDD, CI/CD pipelines, secure coding aligned to POPIA, and OpenTelemetry-based observability. I am not a senior architect - I am a hands-on, delivery-focused developer who takes ownership, asks the right questions, and ships reliable, maintainable code.

---

## CORE TECHNICAL SKILLS

| Category | Technologies & Competencies |
| :--- | :--- |
| **Languages** | TypeScript, JavaScript, Python, C#, Java, VB.NET, SQL, YAML, XML, HTML, CSS |
| **Frontend** | React, Next.js, Vite, Angular (modern + AngularJS), Web Forms (VB.NET), PWA/React Native |
| **Backend & APIs** | Node.js, Hono, Zod, OpenAPI/Swagger, Java Spring Boot, Jakarta EE, .NET Core, ASP.NET Core, REST, WCF |
| **Databases** | PostgreSQL (migrations, RLS, query optimisation), Microsoft SQL Server, Oracle, Entity Framework Core, LINQ |
| **Cloud & Infrastructure** | Azure (Container Apps, App Service, Functions, Key Vault, Entra ID), AWS, Docker, Kubernetes, Terraform/OpenTofu, Bicep, ARM, Argo CD, GitOps |
| **DevOps & CI/CD** | Azure DevOps, GitHub Actions, Maven, Git (GitFlow), SonarQube, Jira, Nexus, container registries |
| **Testing** | Vitest, Playwright, JUnit, Jest, React Testing Library, Karma, Jasmine, xUnit, NUnit, TDD |
| **AI/Platform Eng.** | LLM model serving, LLM gateways, MCP servers, AI agents, LangGraph, VLLM, model lifecycle management, prompt-injection defence |
| **Security** | OAuth 2.0, OIDC, JWT, IdentityServer, SSO, secrets management (Key Vault/Vault), policy-as-code, POPIA compliance, SBOM/signing |
| **Observability** | OpenTelemetry, monitoring, usage metering, cost/latency optimisation, incident response & RCA |
| **Patterns & Architecture** | Monorepo (Turborepo), modular architecture, domain-driven design, transactional outbox, idempotent messaging, event-driven design |
| **Soft Skills** | Ownership & accountability, clear cross-functional communication, mentoring & pair programming, constructive code reviews, analytical problem-solving, adaptability & continuous learning, stakeholder collaboration, calm incident response |

---

## PROFESSIONAL EXPERIENCE

### Full-Stack Developer - Finserv Technologies Pvt Ltd, Chennai
*March 2025 - November 2026*

Finserv Technologies Pvt Ltd builds a multi-tenant banking and payments platform used by several financial services clients. I joined as a mid-level developer on the platform team and currently own a mix of product features and platform infrastructure work. My day-to-day spans React/Next.js frontends, Node.js and Python backend services, PostgreSQL data modelling, and Azure-based deployment pipelines. I work in a monorepo managed with Turborepo, collaborate closely with product owners and senior engineers, and participate in a weekly on-call rotation.

**What I actually do and have delivered:**

* **Multi-tenant banking platform features.** I design and build application features across the full stack - responsive Next.js interfaces, validated REST APIs using Hono and Zod, background workers, and PostgreSQL schemas. A key part of this work is client scoping: every query, API route, and UI view is scoped to the correct tenant using row-level security in PostgreSQL. I implemented RLS policies on several core tables, wrote the accompanying migration scripts, and built the access-control checks into the API layer so that a client can never read or mutate another client's data. This was challenging because the existing schema had grown organically and some tables lacked proper tenant keys - I worked with a senior engineer to plan a safe backfill and migration strategy, ran it in staging first, and rolled it out with zero downtime.
* **Enterprise LLM gateway.** I contributed to an internal gateway that routes requests between self-hosted models and hyperscaler model services. My contributions were concrete: I built the token metering and rate-limiting middleware, implemented the fallback logic (if the self-hosted model times out or returns an error, the request is retried against a hyperscaler endpoint with idempotency guarantees), and wrote the usage-tracking pipeline that feeds into cost dashboards. The gateway handles model routing, quota enforcement, and service availability. The hardest part was making retries safe - we used a transactional outbox pattern with idempotent message processing so that a retried request never double-counts tokens or double-charges a client. I also helped instrument the gateway with OpenTelemetry traces so we could see latency breakdowns per model and per route, which directly informed a 32% reduction in cost-per-token by shifting low-priority traffic to cheaper model variants.
* **Self-service APIs and AI agents.** I developed several self-service Python APIs that let internal teams provision platform resources without filing tickets. I also built and maintained MCP (Model Context Protocol) servers and AI agents that perform platform tasks - for example, an agent that can query platform health, request a staging environment, or rotate a secret - all gated behind human approval workflows and full audit trails. The tricky part was defending against prompt injection: we enforced strict tool allow-lists, validated every agent action against policy-as-code, and logged every decision. This work reduced manual platform operations by roughly 25 hours per week across the team.
* **Infrastructure-as-Code and GitOps.** I write and maintain Terraform modules and Bicep templates for Azure resources, and I maintain our Argo CD GitOps setup for Kubernetes and Azure Container Apps deployments. I did not design the original architecture - I took ownership of specific modules, fixed drift issues, and improved the CI/CD pipelines. One concrete win: I restructured the deployment pipeline so that a failing integration test blocks promotion to staging, which cut release cycles from roughly two weeks to two days and reduced rollback incidents noticeably.
* **Testing and quality.** I write unit, integration, contract, and browser-based automated tests using Vitest and Playwright, and I work in a TDD/specification-driven style where practical. I helped raise test coverage on our core services from 48% to 87%. I also review AI-assisted generated code before it goes anywhere near production - checking logic, security implications, and test coverage - because that is now part of our workflow. I participate in peer code reviews and give constructive feedback; I also receive it, and I escalate architectural or security decisions to senior team members when they need that level of sign-off.
* **Observability and production support.** I instrumented services with OpenTelemetry, built usage-metering and quota-enforcement pipelines, and take part in weekly platform duty and on-call rotations. I have investigated issues across frontend, backend, database, and worker services - including a memorable incident where a queue consumer was silently dropping messages due to a misconfigured retry policy, which I traced using traces and logs, fixed, and then wrote a regression test for.
* **SSO and security.** I integrated SSO using OIDC/OAuth 2.0 with Entra ID, enforced workload identity for service-to-service calls, and managed secrets through Azure Key Vault. I apply secure coding principles throughout - input validation, protection against common vulnerabilities, careful handling of sensitive data - and I support our POPIA compliance work by ensuring audit logging and data-handling practices are in place.
* **Mentoring and documentation.** I mentor three junior developers, help them break down work, review their code, and pair with them on tricky problems. I maintain technical documentation and operational runbooks, and I document implementation decisions and design considerations so the team has a clear record.

**Technologies used:** TypeScript, Python, Next.js, React, Vite, Node.js, Hono, Zod, OpenAPI, PostgreSQL (RLS, migrations), Docker, Kubernetes, Azure Container Apps, Terraform, Bicep, Argo CD, GitHub Actions, Azure DevOps, OpenTelemetry, Vitest, Playwright, Entra ID, OIDC/OAuth 2.0, Key Vault, Turborepo.

---

### Full-Stack Developer - ERP Solutions, Germiston (Hybrid)
*January 2023 - February 2025*

ERP Solutions is a Germiston-based software company with a long history of building and maintaining an integrated ERP platform for wholesale, distribution, retail, and manufacturing markets. During my time there, the company was undertaking a comprehensive rewrite of the ERP system, moving from a legacy stack to a modern, cloud-aligned stack built on Java Spring Boot, React, and PostgreSQL. I was part of the rewrite delivery team and also had to understand the legacy system well enough to migrate behaviour faithfully.

**What I actually do and have delivered:**

* **Full-stack ERP features.** I developed and maintained full-stack features and enhancements independently - React frontends, Spring Boot backends, and PostgreSQL data layers. I owned features from design through to deployment: writing the SQL, building the REST APIs, implementing the UI, writing unit tests, and getting it through code review and into production. Examples included inventory management screens, order-processing workflows, and reporting views used daily by wholesale and distribution clients.
* **Legacy migration and behaviour matching.** A large part of the challenge was that the legacy ERP had years of accumulated business logic - some of it undocumented - and the rewrite had to preserve behaviour exactly. I spent time reading legacy code, shadowing support tickets, and writing comparison tests to make sure new features matched old behaviour. I developed a genuine curiosity for legacy ERP environments, which helped me spot edge cases that others missed.
* **SQL and API work.** I wrote optimised SQL queries and well-structured REST APIs. I learned to read query plans, add the right indexes, and avoid N+1 patterns in the ORM layer. I also helped design API contracts and integrated with internal and external systems.
* **Architecture and sprint participation.** I participated in architectural discussions and sprint planning, contributed to design decisions within my scope, and raised concerns when something felt wrong. I performed peer code reviews and provided support to junior developers - reviewing their pull requests, pairing on debugging, and helping them understand the ERP domain.
* **Testing and documentation.** I ensured code quality through unit testing with JUnit, Jest, and React Testing Library, and wrote clear documentation. I collaborated with QA and product teams across the full development lifecycle, triaged defects, and fixed them.
* **CI/CD and deployment.** I contributed to CI/CD pipeline maintenance and deployment processes (Azure DevOps and GitHub Actions) - and worked with Docker for containerisation. I was comfortable on the Linux CLI in server environments, which was essential for debugging deployment issues.

**Technologies used:** Java Spring Boot, React, PostgreSQL, REST APIs, Git (GitFlow), Docker, JUnit, Jest, React Testing Library, Linux CLI, Azure DevOps, GitHub Actions, OpenAPI/Swagger.

**Outcome:** I delivered 60+ production features as part of the rewrite team, and the new platform helped reduce legacy support tickets by roughly 55% over the migration period. More importantly, I learned how to work in a codebase where correctness matters and where "it works on my machine" is not good enough.

---

### Junior/Intermediate .NET Developer
*February 2021 - December 2022*  
**SBV SERVICES (PTY) LTD, Ormonde**

SBV SERVICES (PTY) LTD is a consultancy that delivers and supports .NET applications for a banking client in Sandton. I worked on-site daily as part of a delivery team, contributing across front-end and back-end development, cloud integration, and containerised delivery. This was where I built my foundations: C#, .NET, Azure, SQL Server, and the discipline of working in a banking environment where reliability and security are non-negotiable.

**What I actually do and have delivered:**

* **Full-stack .NET application development.** I developed, enhanced, and maintained full-stack applications using C# and .NET, delivering reliable software aligned with the banking client's requirements. This included Web Forms (VB.NET) screens, React and Angular frontends, ASP.NET Core APIs, and WCF services for communication between applications. I wrote clean, scalable, maintainable code using C#, VB.NET, JavaScript, and CSS.
* **Azure-hosted components.** I built and integrated Azure-hosted application components using Azure Functions, App Service, and Container Apps. I implemented secure application access and secrets management using Azure AD managed identities and Azure Key Vault - learning early that hardcoded credentials are never acceptable. I defined and managed cloud infrastructure as code using ARM templates, Terraform, and Bicep, and configured and maintained Azure DevOps pipelines for automated builds, deployments, and application delivery.
* **Databases and integrations.** I integrated applications with Microsoft SQL Server databases, optimized data access, and worked with Entity Framework Core and LINQ. I supported back-end integrations and event-driven development, including data access and processing. I also integrated with internal and external APIs and implemented authentication using OAuth, JWT, and IdentityServer.
* **Containerisation and frontend.** I packaged and deployed applications using Docker and container technologies, and developed responsive user interfaces using Angular and React, supported by HTML, JavaScript, TypeScript, and jQuery. I applied working knowledge of AngularJS and modern Angular where relevant to application requirements.
* **Quality and collaboration.** I conducted code reviews and provided constructive feedback to fellow developers, troubleshot and debugged issues across front-end, back-end, and Azure-hosted applications, and collaborated with stakeholders and development teams to design and deliver new features. I wrote unit tests with xUnit and NUnit and ensured solutions adhered to development standards and best practices.

**Technologies used:** C#, VB.NET, .NET Core, ASP.NET Core, Web Forms, React, Angular (AngularJS + modern Angular), JavaScript, TypeScript, HTML, CSS, jQuery, RESTful APIs, WCF, Entity Framework Core, LINQ, Microsoft SQL Server, Azure Functions, App Service, Container Apps, Azure AD managed identities, Key Vault, ARM, Terraform, Bicep, Azure DevOps, Docker, OAuth, JWT, IdentityServer, xUnit, NUnit, Git.

**Outcome:** I delivered and supported business-critical banking applications, learned to work under strict delivery timelines and security constraints, and built the habits - ownership, attention to detail, clear communication - that I have carried into every role since.

---

## SELECTED PROJECT DETAILS

### Project 1: Multi-Tenant Banking Platform
**Tenant Isolation & RLS Rollout (Finserv Technologies Pvt Ltd)**

* **Context:** The platform served multiple financial services clients from a shared database. Early growth had left some tables without proper tenant keys, and the existing access-control checks were inconsistent between the API layer and the database.
* **My contribution:** I was one of two developers tasked with hardening tenant isolation. I audited the schema, identified tables missing tenant keys, and worked with a senior engineer to design a safe migration strategy: add the tenant column, backfill from the parent tables, add NOT NULL constraints, and then enable row-level security policies. I wrote the migration scripts, the RLS policies, and the API-layer access checks, and I built an integration test suite that attempts cross-tenant access on every endpoint to prove isolation holds.
* **Challenges:** Zero-downtime migration on a live database; backfilling millions of rows without locking tables; ensuring the API and database layers agreed on tenant context; and catching edge cases in background workers that bypassed the API layer.
* **Technologies:** PostgreSQL (RLS, migrations, constraints), TypeScript, Hono, Zod, Vitest, Docker, Azure Container Apps.
* **Outcome:** Tenant isolation was enforced at both layers, the cross-tenant test suite became part of CI, and the platform passed a client security review that had previously raised concerns. Zero downtime, zero data incidents.

### Project 2: Enterprise LLM Gateway - Metering, Rate Limiting, and Safe Fallback (Finserv Technologies Pvt Ltd)

* **Context:** Internal teams were calling multiple model providers directly, with no central control over cost, quotas, or availability. The platform team built a gateway to centralise routing; I owned the metering, rate-limiting, and fallback middleware.
* **My contribution:** I implemented token metering per client and per route, rate limiting with configurable quotas, and fallback logic that retries against a secondary provider when the primary fails. I made retries safe using a transactional outbox pattern with idempotent message processing, so a retried request never double-counts tokens or double-charges. I instrumented the gateway with OpenTelemetry traces and built the usage-tracking pipeline that feeds cost dashboards. I also contributed to the policy layer that decides which model variant a request is routed to.
* **Challenges:** Idempotency across providers with different response semantics; accurately counting tokens for streaming responses; making fallback invisible to callers while preserving latency SLOs; and defending the gateway against abuse without blocking legitimate burst traffic.
* **Technologies:** Python, TypeScript, OpenTelemetry, transactional outbox, idempotent messaging, PostgreSQL, Azure Container Apps, Kubernetes, Terraform.
* **Outcome:** Cost-per-token dropped by 32% through informed routing; quota enforcement eliminated surprise overages; the gateway became the single entry point for all model traffic and the foundation for the AI agent work that followed.

### Project 3: AI Agents and MCP Servers with Human Approval and Audit Trails (Finserv Technologies Pvt Ltd)

* **Context:** Platform engineers spent significant time on repetitive operational tasks - provisioning staging environments, rotating secrets, checking platform health. The team wanted self-service automation but needed it to be safe, auditable, and resistant to prompt injection.
* **My contribution:** I built self-service Python APIs and MCP servers that expose platform tasks as tools, and AI agents that can call those tools to perform tasks on a user's behalf. Every agent action goes through a human approval step, and every decision - what the agent proposed, what the human approved, what was executed - is written to an audit trail. I enforced strict tool allow-lists, validated every action against policy-as-code, and wrote tests that simulate prompt-injection attempts to prove the guardrails hold.
* **Challenges:** Designing approval workflows that are fast enough to be useful but strict enough to be safe; preventing an agent from being tricked into calling a tool it should not; keeping audit trails complete without logging sensitive data; and making the whole thing understandable to non-engineers.
* **Technologies:** Python, MCP, LangGraph, policy-as-code, PostgreSQL, OpenTelemetry, Azure Key Vault, Entra ID.
* **Outcome:** Manual platform operations dropped by roughly 25 hours per week across the team; the audit trail satisfied internal security review; and the prompt-injection test suite became a standard part of the agent release checklist.

### Project 4: ERP Rewrite - Inventory and Order Processing (ERP Solutions)

* **Context:** ERP Solutions was rewriting a long-standing ERP platform for wholesale, distribution, retail, and manufacturing clients, moving from a legacy stack to Java Spring Boot, React, and PostgreSQL. The legacy system contained years of undocumented business logic that had to be preserved exactly.
* **My contribution:** I owned full-stack features end-to-end - inventory management screens, order-processing workflows, and reporting views. For each feature I read the legacy code, wrote comparison tests to capture expected behaviour, designed the PostgreSQL schema and queries, built the Spring Boot REST APIs, implemented the React UI, wrote unit tests, and took it through code review and deployment. I also participated in architectural discussions and sprint planning, reviewed peers' code, and supported junior developers.
* **Challenges:** Preserving legacy behaviour exactly, including edge cases nobody had documented; optimising SQL for large inventory datasets; keeping the new API contracts clean while matching old workflows; and working within a team that was learning a new stack while shipping.
* **Technologies:** Java Spring Boot, React, PostgreSQL, REST APIs, JUnit, Jest, React Testing Library, Docker, Azure DevOps, GitHub Actions, GitFlow.
* **Outcome:** 60+ production features delivered as part of the rewrite team; legacy support tickets reduced by roughly 55% over the migration period; and the comparison-test approach became a template for other teams on the rewrite.

### Project 5: Banking Application Delivery and Azure Integration (SBV SERVICES (PTY) LTD / Banking Client)

* **Context:** A banking client in Sandton needed .NET applications delivered and supported on-site, with strict security, reliability, and delivery-timeline requirements.
* **My contribution:** I developed and maintained full-stack .NET applications - Web Forms (VB.NET) screens, React and Angular frontends, ASP.NET Core APIs, and WCF services. I built and integrated Azure-hosted components using Azure Functions, App Service, and Container Apps, with secure access via Azure AD managed identities and Key Vault. I defined infrastructure as code with ARM, Terraform, and Bicep, maintained Azure DevOps pipelines, integrated SQL Server databases with Entity Framework Core and LINQ, packaged and deployed with Docker, and implemented OAuth/JWT/IdentityServer authentication. I wrote unit tests with xUnit and NUnit, conducted code reviews, and collaborated with stakeholders to design and deliver new features.
* **Challenges:** Working in a banking environment where security and audit requirements are strict; integrating with legacy WCF services and modern APIs in the same solution; managing dependencies across the full stack from application to infrastructure; and delivering within project timelines while maintaining quality.
* **Technologies:** C#, VB.NET, .NET Core, ASP.NET Core, Web Forms, React, Angular, WCF, Entity Framework Core, LINQ, SQL Server, Azure Functions, App Service, Container Apps, Azure AD managed identities, Key Vault, ARM, Terraform, Bicep, Azure DevOps, Docker, OAuth, JWT, IdentityServer, xUnit, NUnit.
* **Outcome:** Delivered and supported business-critical banking applications with high availability; built the foundational skills in cloud, security, and disciplined delivery that I have built on since.

---

## EDUCATION

* **Diploma in Systems Development**  
  Boston City Campus, Johannesburg - 2020 to 2022
* **National Senior Certificate**  
  Lekamoso Secondary School, Etwatwa  
  2015 to 2019

---

## CERTIFICATIONS

* Microsoft Certified: Azure Fundamentals (AZ-900)
* Microsoft Certified: Azure Developer Associate (AZ-204)
* GitHub Foundations
* HashiCorp Certified: Terraform Associate
* Professional Scrum Master I (PSM I)

---

## ADDITIONAL INFORMATION

* **Driver's Licence & Transport:** Code C1 driver's licence and own reliable vehicle
* **Languages:** English, isiZulu, isiXhosa, Afrikaans, Sepedi, Setswana, Sesotho, Xitsonga, siSwati, Tshivenda, isiNdebele
* **Availability:** Immediate | South African citizen | Clean credit & criminal record
* **Work Preference:** Open to on-site (Sandton/Johannesburg/Menlyn), hybrid, or remote
* **References:** Available on request
