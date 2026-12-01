# Hi, I'm Pablo 👋

🌎 **Foreign trade analyst & developer** at a Brazilian customs brokerage firm.
I combine day-to-day customs clearance work with software development: I design the architecture, business rules and tests, and build the tools our operation runs on.

---

## 🚀 What I'm building

### All-in-one SaaS for customs brokerage *(live)*
A complete web platform that runs a customs brokerage operation from start to finish, from opening a process to billing:

- 📂 **Processes**: create and track import and export processes by stage, with follow-up deadline rules, a calendar, a notification center and a workspace overview
- 🛃 **Customs documents**: DUIMP and DU-E (including item entry and editing), import licenses (LI), LPCO and LPCO requests, DTA and certificates of origin
- 🚢 **Cargo & tracking**: shipment tracking and a cargo list built from Siscomex events
- 🧮 **Taxes & costs**: official tariff rates (TEC/TIPI) checked daily, ICMS spreadsheets, freight apportionment per item, costs and expenses
- 💰 **Finance**: accounts receivable, billing with NF-e and NFS-e, bank reconciliation from OFX statements and fee control
- 🤖 **AI**: document extraction, per-process document analysis and chat, PDF reports, and token and cost control
- 📊 **Dashboards**: client and export dashboards with KPIs, plus automatic DU-E monitoring
- 💬 **Team tools**: internal chat (1:1 and groups), a knowledge base, a built-in search assistant and usage reports
- 🔌 **Robots API**: automation agents open and complete processes directly in the platform
- 🔐 Role-based access, data isolation per team, strong password rules and settings per company

### 🔗 Siscomex integrations
Integrations with Brazil's *Portal Único Siscomex* through REST APIs, webhooks and ICP-Brasil digital certificates (mutual TLS): **DUIMP**, **DU-E**, **LPCO** and **CCT**.

### 🤖 Automation agents
- Email-driven agents that open import and export processes on their own: they read the email, save attachments to Google Drive, extract data from PDFs and create the process through the API without duplicating it
- Document intelligence: OCR, classification and data extraction from invoices, packing lists and bills of lading
- Read-only bots that track sea cargo, querying only what changed and respecting rate limits
- The previous business day's Central Bank PTAX exchange rate, applied automatically to calculations
- Client KPI dashboards with SLA tracking per stage

---

## 🛠️ Tech stack

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=flat&logo=flask&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat&logo=sqlite&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-D71F00?style=flat&logo=sqlalchemy&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![Render](https://img.shields.io/badge/Render-46E3B7?style=flat&logo=render&logoColor=black)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat&logo=playwright&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat&logo=pandas&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat&logo=pytest&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white)

**Also:** REST APIs · Webhooks · OAuth 2.0 · Gmail & Google Drive APIs · Tesseract OCR · PDF processing · Alembic migrations · cron & task scheduling · AI-assisted development

---

## ✅ How I work

- ☁️ Cloud deployment on **Render**: web services, managed PostgreSQL, Docker, scheduled cron jobs, environment variables, custom domain and DNS
- 🧪 1,000+ automated tests across projects, run before every release
- 🔒 Security first: read-only access where possible, no secrets in code, role-based permissions, LGPD compliance
- 🧠 AI as a development tool: I define the architecture, rules and tests, and use AI to build faster

> 🔐 Most of my work is private because it runs a real business, but I'm happy to talk about it.

---

✉️ pablopitrez@hotmail.com
