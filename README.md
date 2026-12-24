# 👋 Hi, I'm Austin

**English** | [繁體中文](README.zh-TW.md)

I'm a backend engineer with **4+ years of experience in C# / .NET**, working mostly with **ASP.NET Core, EF Core, microservices, and database design**.

I spend most of my time dealing with complex business logic, system performance, and backend architecture. I really enjoy taking messy systems apart and putting them back together into something that's **clean, maintainable, and stable**.

Right now I'm building **MES (Manufacturing Execution System)** backend services on a **microservices architecture**: work orders, dispatching, production reporting, and real-time data from CNC / PLC equipment. Because of that, I care a lot about **stability, scalability, and long-term maintainability**.

Beyond MES, I've also worked on **ERP / CRM and membership systems**: customizing features to fit the business, maintaining and extending existing systems, and building their APIs. That work made me comfortable with the business processes behind enterprise systems and with integrating data between them.

## 🔭 What I've Worked On

- **MES / Industrial Systems**: core MES services in .NET 8, cross-service communication via gRPC, device data ingestion over MQTT, and real-time dashboards (machine status, output, energy usage) pushed with SignalR
- **Hospitality ERP / CRM & Membership**: maintained and extended a hotel & resort ERP / CRM system and built RESTful APIs for a membership app (cross-border project)
- **Image Management Platform**: backend for a photo warehouse system with automated FFmpeg processing (thumbnails, watermarks), async jobs via BackgroundService + AWS SQS, and storage on S3 / MinIO
- **Internal Enterprise Systems**: migrated WinForms tools to ASP.NET MVC and built internal workflows such as asset management with barcode scanning

## 🚀 Side Projects

### [DeviceSimulator](https://github.com/AustinWu2023/DeviceSimulator)

An industrial device simulator for developing and testing the systems that consume equipment data. Add virtual CNCs, PLCs, and energy meters from a web UI, control their production state, trigger alarms or simulate disconnects, and publish their data to **MQTT** at the interval you set.

- **CNC**: ITRI-format devices, plus FANUC, Mazak, SINUMERIK, and Mitsubishi M80 / M800 with a built-in machining cycle that keeps spindle, feed, coordinates, and part count consistent
- **PLC**: custom tags with fixed, incrementing, random, or toggling values, and address format checks for S7, MELSEC, and SYSMAC
- **Energy meters (Finder)**: voltage, current, power, and accumulated energy, including reversed wiring and meter disconnects
- **Monitoring**: a live dashboard, automatic production run history, and telemetry trend charts

#### 🤖 AI Assistant

Ask about device status, alarms, production output, and telemetry **in plain language**. A **local LLM (Ollama)** answers by calling **read-only tools** through **Microsoft.Extensions.AI**, and no data leaves your machine.

- **Permissions are enforced in code, not in the prompt**: the account and role are checked before every query, so a tricked model still can't reach data the user isn't allowed to see
- **Answers can be checked**: totals and averages are computed by the program, and the data behind each answer is shown as its source
- Tested with 33 questions, including 7 prompt injection and permission attacks, none of which succeeded

#### Under the hood

- **.NET 10** with FastEndpoints and a Blazor Server UI; each simulator is an independent module sharing one MQTT connection layer (MQTTnet)
- **PostgreSQL** (EF Core) for settings and production history, and optional **InfluxDB 3** for telemetry
- Cookie sign-in with role-based permissions shared by the pages, the REST API, and the AI assistant
- **Aspire** and **OpenTelemetry** for local development and observability, deployment with Docker Compose, and xUnit + Testcontainers tests in GitHub Actions

### [ReviewLens](https://github.com/AustinWu2023/ReviewLens)

A local-first C# code reviewer that **cites the official Microsoft docs behind every finding**. I built it because cloud AI token quotas run out fast when every change and pull request gets reviewed: ReviewLens runs entirely on your own machine, so it **spends no cloud AI tokens** and **source code never leaves the machine**.

#### How it works

- **Roslyn** finds the issues it can confirm for certain: compiler diagnostics, the official CA analyzers, and 27 custom rules (naming, async, DbContext lifetime, authorization, caching)
- **RAG over the official .NET docs** (bge-m3 + pgvector) attaches the guideline behind each finding, so the model doesn't answer from memory
- A **local LLM (Ollama)** writes the fix. Its output is checked against line numbers, citations, and the guideline text; when the evidence isn't enough, the finding is marked **"needs human review"** instead of guessed

#### Under the hood

- **.NET 10** with FastEndpoints, Clean Architecture + DDD enforced by architecture tests, and a Blazor Server upload page
- Reviews only the changed lines of a Git diff, exports HTML reports, and can post findings as GitHub pull request comments
- Measured with its own evaluation sets: 100% top-5 retrieval hit rate, 23 / 23 Roslyn cases at the expected lines, 0.84 s average review time

## 🛠️ Tech Stack

### Backend
- **C# / .NET 10**, **.NET 8**, .NET 6, .NET Framework 4.8
- **ASP.NET Core Web API**, FastEndpoints, RESTful APIs
- **EF Core**, LINQ, BackgroundService

### Frontend
- **Blazor Server**
- JavaScript, jQuery, Bootstrap

### Architecture & Integration
- Microservices, Modular Monolith, Clean Architecture
- **gRPC** – service-to-service communication
- **MQTT** – real-time device & machine communication
- **SignalR / WebSocket** – real-time push to clients
- **AWS SQS** – asynchronous processing

### Data Layer
- **Relational DB**: PostgreSQL, MSSQL, MySQL (schema design, stored procedures, query optimization)
- **Vector Search**: pgvector
- **In-memory Cache**: Redis
- **Time-series Storage**: InfluxDB
- **Object Storage**: AWS S3, MinIO

### Testing & Code Quality
- xUnit, Moq, Playwright, Testcontainers
- Unit, integration, architecture, and end-to-end testing

### DevOps & Infrastructure
- **Docker / Docker Compose** – containerized services
- **Aspire** – local development orchestration
- **OpenTelemetry** – metrics and tracing
- **Kubernetes** – microservices orchestration
- **Jenkins / Argo CD / GitHub Actions** – CI/CD and GitOps deployment
- Git, Azure DevOps, GitLab

### AI-Assisted Development
- Claude Code, OpenAI Codex, OpenSpec
- Building LLM-powered features in .NET: Ollama (local LLM), Microsoft.Extensions.AI, tool calling, RAG
- Static analysis with **Roslyn** (custom analyzers and code review rules)
- AI-assisted code review, test design, and spec-driven development
- Integrating AI agents into engineering workflows (e.g. auto-generating issues and task descriptions)

---

I like learning new technologies, but I care even more about putting them into production. AI is no exception: what interests me is not the demo, but making LLM features **reliable enough to ship**.

In my side projects, that means:

- **Grounded answers**: the LLM answers through read-only tools or retrieved official docs (RAG), not from memory
- **Verified output**: line numbers, citations, and quoted guideline text are checked before anything is shown; when the evidence isn't enough, it says so instead of guessing
- **Running on-prem**: local models through Ollama, so the data stays inside the company and usage doesn't depend on cloud token quotas
- **Measured, not assumed**: evaluation sets for retrieval and review quality, so each change shows whether things actually got better

Instead of chasing trends, I enjoy steadily improving systems until they're reliable, predictable, and easy to operate over the long term.

## 🤝 Let's Work Together

I'm happy to talk if you're working on:

- **AI in internal systems**: grounding LLMs in company data, documents, or equipment data with RAG and tool calling, especially when data can't leave the company
- **AI-assisted development workflows**: code review, test design, and spec-driven development with Claude Code or local models
- **MES / industrial systems**: device data ingestion (MQTT, CNC / PLC), real-time dashboards, and simulating devices to test the systems that receive their data
- **ERP / CRM systems**: customizing features to fit your business, maintaining and extending existing ERP / CRM and membership systems, building their APIs, and integrating data with other systems
- **.NET backend architecture & refactoring**: microservices or modular monoliths, performance tuning, refactoring hard-to-maintain code, and modernizing legacy systems

📫 How to reach me: satozeus@gmail.com
