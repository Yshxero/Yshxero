<div align="center">

# Ray Simon Bantaculo

**Software Engineer · Full-Stack Developer · Computer Engineer**

Building production web platforms, AI/RAG pipelines, offline-first Rust/Tauri apps, mobile tools, and IoT systems.

[![Portfolio](https://img.shields.io/badge/Portfolio-rsbantaculo.is--a.dev-0F172A?style=for-the-badge&logo=vercel&logoColor=white)](https://rsbantaculo.is-a.dev)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Ray_Simon_Bantaculo-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/bantaculo-raysimon/)
[![Email](https://img.shields.io/badge/Email-rsbantaculo.dev%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:rsbantaculo.dev@gmail.com)

</div>

---

### About Me

- **Full-Stack & Systems:** End-to-end delivery across **React / Next.js**, **Node.js / Express**, **FastAPI**, **PostgreSQL / Prisma**, **MongoDB**, and **Redis** — with strict schema validation (`Zod` / `Pydantic`), atomic transactions, and background queues.
- **AI, ML & Automation:** Built multimodal RAG pipelines (**Qdrant**, **BGE-M3**, **PaddleOCR**, **Gemini**), trained tabular ML models (**LightGBM**), and engineered **n8n** + **Playwright** automation workflows.
- **Desktop, Mobile & Hardware:** Comfortable across the stack from **Tauri v2 + Rust** encrypted local apps and **React Native / Flutter / Kotlin** mobile apps down to **ESP32 / Raspberry Pi** IoT telemetry.
- **Track Record:** Shipped **6 zero-rollback production releases** during my internship at Ordlabs; maintained **95%+ accuracy** evaluating multimodal AI datasets at Remotasks / Scale AI.
- **Background:** B.S. in Computer Engineering graduate (**USTP**, June 2026) · **Cisco CCNA (SRWE)** · **EF SET C1 Advanced** (C2 Reading & Writing).

---

### Featured Projects

| Project | Domain | What It Does | Core Stack | Links |
| :--- | :--- | :--- | :--- | :--- |
| **Remo RAG** | AI & RAG | Multimodal RAG platform (PDF, DOCX, PPTX, Excel, scanned images) with hybrid dense/sparse vector search, reranking, OCR, SSE streaming, and Prometheus/Grafana monitoring. | `FastAPI` `Next.js` `Qdrant` `BGE-M3` `PaddleOCR` `Gemini` `Docker` | [Portfolio](https://rsbantaculo.is-a.dev) |
| **TANIM** *(BS CpE Thesis)* | AI · IoT | IoT soil-health monitoring & bilingual (EN/FIL) crop recommendation platform trained on 1,000+ soil samples (**82.29%** LightGBM accuracy, **100%** UAT pass rate, **84.25/100** SUS score). | `React` `React Native` `FastAPI` `LightGBM` `Supabase` `ESP32` `Leaflet` | [Portfolio](https://rsbantaculo.is-a.dev) |
| **Senior Systems** | Desktop · Mobile | 100% offline, zero-network senior citizen record manager with CSV import/export + duplicate detection, paired with a companion Android app. | `Tauri v2` `Rust` `Next.js` `SQLite` `React Native` `Expo` | [Desktop](https://github.com/Yshxero/senior-systems-desktop) · [Mobile](https://github.com/Yshxero/senior-systems-mobile) |
| **Password Manager** | Desktop · Security | Local-first encrypted desktop vault using **Argon2** key derivation, **ChaCha20-Poly1305** encryption, mutex-guarded state, and 15s auto-clearing password reveal. | `Tauri v2` `Rust` `React 19` `TypeScript` `Argon2` `ChaCha20` | [Portfolio](https://rsbantaculo.is-a.dev) |
| **MedBooker** | Full-Stack | Multi-role healthcare booking monorepo with atomic DB transactions (race-condition safe), background job queues, and automated email reminders. | `Next.js` `Express` `Prisma` `PostgreSQL` `Redis` `BullMQ` `Resend` `Docker` | [Portfolio](https://rsbantaculo.is-a.dev) |
| **Apartment Wi-Fi Manager** | Network · Local App | Landlord management tool controlling tenant Wi-Fi on Skyworth GN256VH routers via hardware MAC address whitelisting, 3-level hierarchy, and audit logs. | `Node.js` `Express` `SQLite` `Router API` | [Repo](https://github.com/Yshxero/Apartment-Wi-Fi-Manager) · [Live](https://apartment-wi-fi-manager.vercel.app) |

---

### More Projects & Open Source

<details open>
<summary><b>Web Platforms, Backend & Automation</b></summary>

- **[Barangay Systems](https://github.com/Yshxero/barangay-systems)** — Web-based barangay service & appointment portal for resident document requests, scheduling, and admin approvals (`Next.js`, `Express`, `TypeScript`).
- **Cafe Finder** — Cafe & co-working discovery app for Cagayan de Oro with interactive **Leaflet** maps, Haversine distance calculation, amenity filters, reviews, JWT auth, and admin dashboard (`React`, `Express`, `Prisma`, `PostgreSQL / Supabase`).
- **ResumeTailor AI** — AI-powered ATS resume tailoring monorepo featuring dynamic **LaTeX → PDF** compilation, compatibility scoring, **BullMQ / Redis** queues, and **Cloudflare R2** storage (`Next.js`, `Express`, `Gemini AI`, `Docker`).
- **Scalable Microservices E-Commerce** — Distributed Cart, Orders, Products, and Users services behind an **Nginx** API gateway with **TypeORM / PostgreSQL**, **Redis** cart caching, and Docker Compose.
- **Web Scraper Dashboard** — Modular scraping dashboard with cron scheduling, headless **Playwright** + **Cheerio** extraction, local JSON persistence, and optional **n8n** pipelines (`Next.js 15`, `Express`, `TypeScript`).
- **Auto Tracker** — Automated Google Form batch task submitter with dual routing (**n8n** webhook or direct proxy), rate limiting, HTML response verification, and CSV/JSON export (`Node.js`, `n8n`, `Docker`).
- **ARMS API** *(Internship)* — Release management REST API with 15+ endpoints, semantic versioning, tamper-evident audit logs, cascading CRUD, and **Vitest** tests (`Express v5`, `TypeScript`, `MongoDB`, `Zod`).
- **[Listing](https://github.com/Yshxero/Listing)** ([Live](https://listing-seven-omega.vercel.app)) — Full-stack task management app with JWT auth, categories, statuses, and deadlines (`Next.js`, `Express`, `MongoDB`).
- **[Portfolio-Ray](https://github.com/Yshxero/Portfolio-Ray)** ([Live](https://rsbantaculo.is-a.dev)) — Personal portfolio featuring editorial and interactive themes (`Next.js`, `TypeScript`, `Tailwind CSS`).

</details>

<details>
<summary><b>IoT, Embedded, Computer Vision & Mobile</b></summary>

- **TapDrop** — GCash-enabled IoT water vending machine with real-time flow sensor telemetry, dispenser control, and Firebase backend (`ESP32`, `MicroPython`, `Firebase`, `GCash API`).
- **[CPELEX Smart RFID Tollgate](https://github.com/Yshxero/TollGateSystem)** — Offline-first tollgate & access control system with Raspberry Pi sensors, Firebase sync, and a **Flutter** companion app.
- **[Egg-Size Classification](https://github.com/Yshxero/Egg-Size-Classification)** ([Live](https://egg-size-classification.vercel.app)) — Computer vision egg grading system using feature extraction and K-Means clustering (`Python`, `FastAPI`, `ML`).
- **Pahina** — Community book exchange & discovery Android app backed by Firebase (`Kotlin`, `Android Studio`, `Firebase`).
- **Digitals & E-Commerce n8n Suite** — Gemini-powered storybook/PDF studio and Dockerized **n8n** AI agent workflows for support routing, document analysis, and inventory updates.

</details>

---

### Tech Stack

**Languages**

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Rust](https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white)

**Frontend, Mobile & Desktop**

![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=next.js&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![Tauri](https://img.shields.io/badge/Tauri_v2-24C8D8?style=flat-square&logo=tauri&logoColor=black)
![React Native](https://img.shields.io/badge/React_Native-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Expo](https://img.shields.io/badge/Expo-000020?style=flat-square&logo=expo&logoColor=white)
![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)

**Backend, Queues & APIs**

![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=node.js&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=flat-square&logo=prisma&logoColor=white)
![Zod](https://img.shields.io/badge/Zod-3E67B1?style=flat-square&logo=zod&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=flat-square&logo=nginx&logoColor=white)

**Databases, AI & Automation**

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=black)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=flat-square&logo=firebase&logoColor=black)
![Qdrant](https://img.shields.io/badge/Qdrant-DC244C?style=flat-square&logoColor=white)
![LightGBM](https://img.shields.io/badge/LightGBM-9ACD32?style=flat-square&logoColor=black)
![n8n](https://img.shields.io/badge/n8n-EA4B71?style=flat-square&logo=n8n&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logoColor=white)

**DevOps, Observability & IoT**

![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white)
![ESP32](https://img.shields.io/badge/ESP32-E7352C?style=flat-square&logo=espressif&logoColor=white)
![Raspberry Pi](https://img.shields.io/badge/Raspberry_Pi-A22846?style=flat-square&logo=raspberrypi&logoColor=white)
![MicroPython](https://img.shields.io/badge/MicroPython-2B2728?style=flat-square&logo=micropython&logoColor=white)

---

### Experience & Credentials

- **Full Stack Developer Intern** — *Ordlabs* (Jan – Mar 2026) · Shipped 6 production releases across 2 live products with zero rollbacks using Node.js/Express, React, Zod validation, and indexed schemas.
- **AI Data & Evaluation Specialist** — *Remotasks / Scale AI* (Jul – Oct 2026) · Audited multimodal datasets (video, vision, text/code) at **95%+** quality accuracy benchmarks.
- **B.S. in Computer Engineering** — *University of Science and Technology of Southern Philippines (USTP)* (Jun 2026).
- **Certifications** — Cisco **CCNA: Switching, Routing, and Wireless Essentials** · **EF SET C1 Advanced (68/100; C2 Writing & Reading)** · **LaTeX Typesetting Workshop** (One Quantum PH).

---

### GitHub Activity

<div align="center">

<img height="165" src="https://github-readme-stats.vercel.app/api?username=Yshxero&show_icons=true&include_all_commits=true&theme=transparent&hide_border=true&title_color=2F81F7&icon_color=2F81F7&text_color=768390" alt="Ray Simon's GitHub Stats" />
<img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Yshxero&layout=compact&langs_count=8&theme=transparent&hide_border=true&title_color=2F81F7&text_color=768390" alt="Top Languages" />

</div>

---

<p align="center">
  <i>Open to remote, hybrid, and relocation opportunities — let's build something reliable.</i>
</p>
