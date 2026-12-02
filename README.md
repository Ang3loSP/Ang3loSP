# Hello Hi, I'm Angelo Puza 👋

**Full Stack .NET Software Developer (`C#` · `ASP.NET Core` · `React` · `TypeScript`)** based in Johannesburg, South Africa.

I'm one of two in-house developers on a live ASP.NET Core Blazor Server ERP at PMD Dies & Stereos, and I'm completing an NQF Level 5 Full Stack Software Developer qualification. I specialize in root-cause debugging, database concurrency safeguards, and shipping reliable production software.

[![Portfolio](https://img.shields.io/badge/Portfolio-angelo--puza.co.za-1F3864?style=for-the-badge&logo=vercel&logoColor=white)](https://angelo-puza.co.za)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/angelo-puza-394b28266/)

---

## 🔭 What I'm up to

- 💼 **Junior Software Developer at PMD Dies & Stereos** (Jul 2026 – Present): Shipped **57 merged pull requests (128 commits, 50+ deliverables)** to a live production ERP, plus internal tools built from scratch
- 🚀 Maintaining **DispatchTrack**, my flagship full-stack logistics dispatch platform (live in production)
- 🗺️ Recently shipped an integrated **dispatch route-planning module** (`C#`, `Blazor Server`, `Dapper`, `TomTom Geocoding API`, `Leaflet/OpenStreetMap`) that geocodes addresses, clusters stops into optimized trips, and generates driver TripSheets
- 📚 Completing an **Occupational Certificate: Full Stack Software Developer (NQF Level 5)** at AIE
- 🐍 Expanding my Python skills alongside daily C# / .NET and TypeScript work
- 🔎 Open to **Junior Full-Stack or .NET Software Developer** opportunities in South Africa or remote

---

## 💼 Professional work

At PMD Dies & Stereos I extend **PMDEdge (PMDOnline)**, a live ASP.NET Core Blazor Server production management ERP spanning quoting, job tickets, production, warehouse/dispatch, invoicing, and admin modules. The repository is private, but here is what I have delivered:

- **Quoting & Invoicing Reliability:** Eliminated customer pricing discrepancies across 5 quoting modules, locked PDF previews strictly to selected ticket revisions, guarded discount calculations against value-swap defects, and resolved an invoicing wizard crash
- **Concurrency & Data Integrity:** Serialized job-ticket cloning via SQL Server `sp_getapplock` to eliminate ID race conditions, engineered a fail-closed production hold preventing premature task release on queried tickets, prevented routing to inactive staff, and built an Undo Supersede recovery workflow
- **Workflows & SQL Migrations:** Delivered full-stack business workflows backed by idempotent SQL migration and rollback scripts, including an alternative cutting-machine workflow, popup-first revision selection with a live cool-off countdown, priority task delegation, and real-time warehouse picking alerts
- **Blazor UI & Automated Testing:** Resolved Blazor Server lifecycle refresh hangs and CSS stacking-context modal traps; refactored QC checklist gating across revisions and product categories (**36 passing xUnit tests**) and validated operator shift clock-in rules against a 20-case truth table
- **Internal Platforms:** Designed and built **Flexopedia** (an embedded ERP knowledge base with interactive process diagrams and governance checklists) alongside a Python-indexed site-wide search engine with weighted relevance scoring and ARIA-accessible dark/light UI
- Every change root-caused and runtime-verified before release via Azure DevOps and GitHub

---

## ⭐ Featured projects

### [DispatchTrack](https://github.com/Ang3loSP/DispatchTrack) | [Live demo](https://dispatchtrack.onrender.com)
Role-based dispatch platform (Admin, Dispatcher, Driver) with a live dashboard and mobile-first driver portal, deployed at $0/month as a single multi-stage Docker container.
- JWT authentication (15-min access tokens) with rotating SHA-256 hashed httpOnly refresh tokens, replay detection, and rate-limited endpoints
- Server-enforced job state machine (`Pending → Assigned → InTransit → Delivered/Failed`) with PostgreSQL `xmin` optimistic concurrency and full audit history
- Cache-aside Redis caching (30s TTL) with transparent PostgreSQL fallback, **50 xUnit integration tests**, Docker, and GitHub Actions CI/CD
- WCAG AA accessible React frontend (TanStack Query, Tailwind v4, 8 custom UI primitives) and 5 Architecture Decision Records (ADRs)
- **Stack:** React 19, TypeScript, ASP.NET Core 10, PostgreSQL, Redis, Docker, GitHub Actions

> The demo runs on a free tier, so the first load after idle can take 30–50 seconds.

### [TechStock IMS](https://github.com/Ang3loSP/TechStock-IMS)
Role-secured inventory management system with a public REST API, live analytics dashboard, and 5-minute in-memory caching with write-invalidation.
- Layered Controller-Service-Repository architecture, custom security/logging middleware, and xUnit + Moq unit tests
- **Stack:** ASP.NET Core 8 MVC, C#, EF Core, SQL Server, ASP.NET Identity

### [BugTrack](https://github.com/Ang3loSP/BugTrack)
QA-focused defect and test-case management system.
- Server-enforced bug lifecycle (`New → In Progress → Fixed → Retest → Closed/Reopened`) with per-execution run history
- Bidirectional bug-to-test-case traceability and a dashboard summarizing open defects and pass rates
- **Stack:** ASP.NET Core 8 MVC, C#, EF Core, SQL Server, Bootstrap 5

### [SmartGear Online](https://github.com/Ang3loSP/SmartGear-Online) | [Live demo](https://smartgear-angelopuza-bge0fma2hcfzfwdf.southafricanorth-01.azurewebsites.net/)
Full-stack e-commerce platform with product catalog, cart, authentication, and order processing over a code-first database, deployed to Azure with CI/CD.
- **Stack:** ASP.NET Core 8 MVC, C#, EF Core, SQL Server, SignalR, Azure

---

## 🛠️ Tech stack

![C#](https://img.shields.io/badge/C%23-239120?style=flat-square&logo=csharp&logoColor=white)
![.NET](https://img.shields.io/badge/.NET-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![Blazor](https://img.shields.io/badge/Blazor-512BD4?style=flat-square&logo=blazor&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)

![SQL Server](https://img.shields.io/badge/SQL%20Server-CC2927?style=flat-square&logo=microsoftsqlserver&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![Entity Framework](https://img.shields.io/badge/EF%20Core-512BD4?style=flat-square&logo=dotnet&logoColor=white)

![Azure](https://img.shields.io/badge/Azure-0078D4?style=flat-square&logo=microsoftazure&logoColor=white)
![Azure DevOps](https://img.shields.io/badge/Azure%20DevOps-0078D7?style=flat-square&logo=azuredevops&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

![xUnit](https://img.shields.io/badge/xUnit-5E1F87?style=flat-square&logo=dotnet&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=flat-square&logo=powerbi&logoColor=black)
![Leaflet](https://img.shields.io/badge/Leaflet-199900?style=flat-square&logo=leaflet&logoColor=white)
![Visual Studio](https://img.shields.io/badge/Visual%20Studio-5C2D91?style=flat-square&logo=visualstudio&logoColor=white)
![VS Code](https://img.shields.io/badge/VS%20Code-007ACC?style=flat-square&logo=visualstudiocode&logoColor=white)

---

## 🧪 How I work

- **Root-cause first:** I trace why something broke before writing a fix, then verify it at runtime
- **Testing matters:** xUnit and Moq unit tests, plus integration tests with `WebApplicationFactory`
- **Document decisions:** My projects include READMEs and ADRs explaining architectural trade-offs
- **Honest about limits:** Each project documents its known limitations and edge cases

---

## 🌍 Languages

English, Zulu & Xhosa (fluent)

---

## 📫 Let's connect

- 🌐 [Portfolio](https://angelo-puza.co.za)
- 💼 [LinkedIn](https://www.linkedin.com/in/angelo-puza-394b28266/)
