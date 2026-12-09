# 👋 嗨，我是 Austin

[English](README.md) | **繁體中文**

我是一名後端工程師，擁有 **4 年以上 C# / .NET 開發經驗**，主要專注於 **ASP.NET Core、EF Core、微服務架構與資料庫設計**。

我大部分的時間都在處理複雜的業務邏輯、系統效能與後端架構。我很享受把雜亂的系統拆開、再重新組裝成 **乾淨、好維護、穩定** 的樣子。

目前我在 **微服務架構** 下開發 **MES（製造執行系統）** 後端服務，涵蓋工單管理、派工、報工，以及來自 CNC / PLC 設備的即時資料處理。也因為這樣，我特別重視系統的 **穩定性、擴充性與長期可維護性**。

除了 MES，我也做過 **ERP / CRM 與會員系統**：依業務需求客製化功能、維護與擴充既有系統，並開發對外的 API。這些經驗讓我很熟悉企業系統常見的業務流程，以及系統之間的資料串接。

## 🔭 做過的事

- **MES / 工業系統**：以 .NET 8 開發 MES 核心服務，透過 gRPC 進行跨服務溝通、以 MQTT 串接設備資料，並使用 SignalR 推播即時看板（設備狀態、產量統計、能源消耗）
- **飯店 ERP / CRM 與會員系統**：維護並擴充飯店度假村 ERP / CRM 系統，並開發會員管理 App 的 RESTful API（跨國專案）
- **影像管理平台**：開發影像倉儲系統後端，整合 FFmpeg 自動化影像處理（縮圖、浮水印），透過 BackgroundService + AWS SQS 處理非同步任務，並使用 S3 / MinIO 儲存檔案
- **企業內部系統**：將 WinForms 工具重構為 ASP.NET MVC Web 應用程式，並開發資產管理（含條碼掃描盤點）等內部作業流程

## 🚀 Side Projects

### [FactoryLab](https://github.com/AustinWu2023/FactoryLab)

工業設備資料模擬平台，用來測試 MES / IoT 接收端系統的穩健性。虛擬的 CNC、PLC 與感測器設備透過 MQTT 發送遙測資料，並依劇本注入重複訊息、序號缺漏、亂序、斷線等故障情境。

#### 🤖 AI 設備問答助理

用 **自然語言** 直接詢問設備狀態、即時遙測數值與模擬執行情況。由 **本機 LLM（Ollama）** 透過 **Microsoft.Extensions.AI** 呼叫 **唯讀工具** 查詢系統資料後回答，答案都有真實資料依據、不是憑空猜測，而且資料不會離開本機。

#### 技術架構

- **.NET 10** Modular Monolith，搭配 FastEndpoints、Blazor Server 儀表板與 SignalR 即時更新
- **RabbitMQ**（AMQP + MQTT plugin）搭配 Outbox / Inbox 模式確保訊息可靠傳遞，資料庫使用 **PostgreSQL**
- 一行 `docker compose up` 即可在本機啟動

### [ReviewLens](https://github.com/AustinWu2023/ReviewLens)

在本機執行的 C# Code Review 工具，**每個問題都附上 Microsoft 官方文件的依據**。會做這個專案，是因為雲端 AI 服務的 token 用量有限，每次修改、每個 Pull Request 都審查的話，額度很快就用完；ReviewLens 整個流程都在本機執行，**不花雲端 AI 的 token**，**程式碼也不會離開本機**。

#### 運作方式

- **Roslyn** 先找出可以確定的問題：編譯器診斷、官方 CA 分析器，以及 27 條自訂規則（命名、async、DbContext 生命週期、授權、快取）
- **RAG** 從 .NET 官方文件找出每個問題對應的規範（bge-m3 + pgvector），模型不必憑記憶回答
- **本機 LLM（Ollama）** 寫出改善建議，輸出必須通過行號、引用與規範原文的驗證；依據不足時標示 **「需要人工確認」**，不捏造答案

#### 技術架構

- **.NET 10**，搭配 FastEndpoints、以架構測試把關的 Clean Architecture + DDD，以及 Blazor Server 上傳頁面
- 可以只審查 Git 異動的行、輸出 HTML 報告，也能把問題留言到 GitHub Pull Request
- 以自建的評估集量測：官方文件檢索 Top-5 命中率 100%、Roslyn 案例 23 / 23 在預期行號回報、平均 0.84 秒完成審查

## 🛠️ 技術堆疊

### 後端開發
- **C# / .NET 10**、**.NET 8**、.NET 6、.NET Framework 4.8
- **ASP.NET Core Web API**、FastEndpoints、RESTful APIs
- **EF Core**、LINQ、BackgroundService、FluentValidation

### 前端
- **Blazor Server**
- JavaScript、jQuery、Bootstrap

### 架構與系統整合
- 微服務、Modular Monolith、Clean Architecture
- **gRPC** – 服務間通訊
- **MQTT** – 設備與機台即時通訊
- **SignalR / WebSocket** – 即時資料推播
- **RabbitMQ** – AMQP 訊息傳遞，搭配 Outbox / Inbox 模式
- **AWS SQS** – 非同步處理

### 資料層
- **關聯式資料庫**：PostgreSQL、MSSQL、MySQL（資料庫設計、Stored Procedure、SQL 查詢效能調校）
- **向量檢索**：pgvector
- **記憶體快取**：Redis
- **時序資料庫**：InfluxDB
- **物件儲存**：AWS S3、MinIO

### 測試與程式品質
- xUnit、Moq、Playwright、Testcontainers、NetArchTest
- 單元測試、整合測試、架構測試、端對端測試（E2E）

### DevOps 與基礎設施
- **Docker / Docker Compose** – 服務容器化
- **Kubernetes** – 微服務容器調度
- **Jenkins / Argo CD / GitHub Actions** – CI/CD 與 GitOps 部署
- Git、Azure DevOps、GitLab

### AI 輔助開發
- Claude Code、OpenAI Codex、OpenSpec
- 在 .NET 中開發 LLM 功能：Ollama（本機 LLM）、Microsoft.Extensions.AI、Tool Calling、RAG
- 使用 **Roslyn** 做靜態分析（自訂分析規則與程式碼審查）
- AI 輔助程式碼審查、測試設計與規格驅動開發（Spec-Driven Development）
- 將 AI Agent 整合進工程流程（例如自動建立 Issue 與產生任務描述）

---

我喜歡學新技術，但更在意能不能真正把它用在正式環境裡。AI 也是一樣：我感興趣的不是展示效果，而是讓 LLM 功能**可靠到能夠上線**。

在 Side Projects 中，我是這樣做的：

- **回答要有依據**：LLM 透過唯讀工具或檢索到的官方文件（RAG）回答，不憑記憶作答
- **輸出要經過驗證**：行號、引用和規範原文都先檢查過才顯示；依據不足時直接說明，不捏造答案
- **在地端執行**：透過 Ollama 使用本機模型，資料不離開公司，用量也不受雲端 token 額度限制
- **用數據說話**：建立檢索與審查品質的評估集，每次修改都能確認是不是真的變好

比起追逐潮流，我更享受一步步改善系統，直到它變得可靠、可預期，並且能長期穩定地維運。

## 🤝 合作機會

如果你正在做以下這些事，歡迎與我聊聊：

- **企業內部系統導入 AI**：用 RAG 與 Tool Calling 讓 LLM 根據公司的資料、文件或設備資料回答，特別是資料不能離開公司的情境
- **AI 輔助開發流程**：用 Claude Code 或本機模型做程式碼審查、測試設計與規格驅動開發
- **MES / 工業系統**：設備資料收集（MQTT、CNC / PLC）、即時儀表板，以及驗證接收端系統的穩健性
- **ERP / CRM 系統**：依業務需求客製化功能、維護與擴充既有的 ERP / CRM 與會員系統、開發 API，以及與其他系統的資料串接
- **.NET 後端架構與重構**：微服務或 Modular Monolith、效能調校、重構難以維護的程式碼，以及舊系統的現代化

📫 聯絡方式：satozeus@gmail.com
