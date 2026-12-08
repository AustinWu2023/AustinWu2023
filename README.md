# 👋 Hi, I'm Austin

**English** | [繁體中文](README.zh-TW.md)

I'm a backend engineer with **4+ years of experience in C# / .NET**, working mostly with **ASP.NET Core, EF Core, microservices, and database design**.

I spend most of my time dealing with complex business logic, system performance, and backend architecture. I really enjoy taking messy systems apart and putting them back together into something that's **clean, maintainable, and stable**.

Right now I'm building **MES (Manufacturing Execution System)** backend services on a **microservices architecture**: work orders, dispatching, production reporting, and real-time data from CNC / PLC equipment. Because of that, I care a lot about **stability, scalability, and long-term maintainability**.

## 🔭 What I've Worked On

- **MES / Industrial Systems**: core MES services in .NET 8, cross-service communication via gRPC, device data ingestion over MQTT, and real-time dashboards (machine status, output, energy usage) pushed with SignalR
- **Hospitality ERP / CRM & Membership**: maintained and extended a hotel & resort ERP / CRM system and built RESTful APIs for a membership app (cross-border project)
- **Image Management Platform**: backend for a photo warehouse system with automated FFmpeg processing (thumbnails, watermarks), async jobs via BackgroundService + AWS SQS, and storage on S3 / MinIO
- **Internal Enterprise Systems**: migrated WinForms tools to ASP.NET MVC and built internal workflows such as asset management with barcode scanning

## 🚀 Side Project

### [FactoryLab](https://github.com/AustinWu2023/FactoryLab)

An industrial device data simulator for testing MES / IoT receivers. Virtual CNC, PLC, and sensor devices publish telemetry over MQTT, driven by scripted scenarios that inject faults such as duplicates, sequence gaps, out-of-order messages, and disconnects.

#### 🤖 AI Device Assistant

Ask about devices, live telemetry, and simulation runs **in plain language**. A **local LLM (Ollama)** answers by calling **read-only tools** through **Microsoft.Extensions.AI**, so every answer is grounded in real system data rather than guesses, and no data leaves your machine.

#### Under the hood

- **.NET 10** modular monolith with FastEndpoints, Blazor Server dashboard, and real-time updates via SignalR
- **RabbitMQ** (AMQP + MQTT plugin) with the outbox / inbox pattern for reliable messaging, plus **PostgreSQL**
- Runs locally with a single `docker compose up`

## 🛠️ Tech Stack

### Backend
- **C# / .NET 10**, **.NET 8**, .NET 6, .NET Framework 4.8
- **ASP.NET Core Web API**, FastEndpoints, RESTful APIs
- **EF Core**, LINQ, BackgroundService, FluentValidation

### Frontend
- **Blazor Server**
- JavaScript, jQuery, Bootstrap

### Architecture & Integration
- Microservices, Modular Monolith, Clean Architecture
- **gRPC** – service-to-service communication
- **MQTT** – real-time device & machine communication
- **SignalR / WebSocket** – real-time push to clients
- **RabbitMQ** – AMQP messaging with the outbox / inbox pattern
- **AWS SQS** – asynchronous processing

### Data Layer
- **Relational DB**: PostgreSQL, MSSQL, MySQL (schema design, stored procedures, query optimization)
- **In-memory Cache**: Redis
- **Time-series Storage**: InfluxDB
- **Object Storage**: AWS S3, MinIO

### Testing & Code Quality
- xUnit, Moq, Playwright, Testcontainers, NetArchTest
- Unit, integration, architecture, and end-to-end testing

### DevOps & Infrastructure
- **Docker / Docker Compose** – containerized services
- **Kubernetes** – microservices orchestration
- **Jenkins / Argo CD / GitHub Actions** – CI/CD and GitOps deployment
- Git, Azure DevOps, GitLab

### AI-Assisted Development
- Claude Code, OpenAI Codex, OpenSpec
- Building LLM-powered features in .NET: Ollama (local LLM), Microsoft.Extensions.AI, tool calling
- AI-assisted code review, test design, and spec-driven development
- Integrating AI agents into engineering workflows (e.g. auto-generating issues and task descriptions)

---

I like learning new technologies, but I care even more about putting them into production.

Instead of chasing trends, I enjoy steadily improving systems until they’re reliable, predictable,
and easy to operate over the long term.

If you’re interested in backend engineering, system architecture, or MES / industrial systems,
feel free to connect.

- 📫 How to reach me: satozeus@gmail.com
