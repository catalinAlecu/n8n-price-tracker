# 📉 AI Price Tracker & Buying Brief Agent

![n8n](https://img.shields.io/badge/n8n-EA4B71?style=for-the-badge&logo=n8n&logoColor=white)
![Google Gemini](https://img.shields.io/badge/Google%20Gemini-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Railway](https://img.shields.io/badge/Railway-0B0D0E?style=for-the-badge&logo=railway&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Firecrawl API](https://img.shields.io/badge/Firecrawl%20API-FF6B35?style=for-the-badge)
![Resend API](https://img.shields.io/badge/Resend%20API-000000?style=for-the-badge)

An autonomous **AI Price Tracking Agent** built with **n8n**, **Google Gemini**, **Firecrawl**, and **Supabase**, deployed 24/7 via Docker on **Railway**. Instead of sending noisy raw price alerts, the agent monitors any e-commerce product URL, analyzes historical pricing data, detects fake discounts, verifies its own math, and delivers an actionable HTML **Buying Decision Brief** directly to your inbox.

## 🛠️ Tech Stack

### AI & Automation
- **n8n (Self-Hosted):** Core workflow orchestration, scheduling (`Schedule Trigger`), conditional routing, and AI Agent runtime.
- **Google Gemini:** Powers structured price/product extraction and the tool-using AI Agent.
- **Agent Tools (`Supabase`, `Calculator`, `Think`):** Enables historical database lookups, exact arithmetic/percentage calculations, and internal self-reflection before output generation.

### Data & Scripting
- **Supabase (PostgreSQL):** Relational database storing tracked products (`products`) and timestamped price records (`price_history`).
- **JavaScript (n8n Code Nodes):** Custom data transformation, price normalization, and change-detection logic.
- **HTML / Inline CSS:** Structured email brief formatting generated dynamically by the agent.

### Integrations & APIs
- **Firecrawl API:** Extracts clean, LLM-ready content from e-commerce product pages.
- **Resend API (HTTPS / REST):** Transactional email delivery over port `443`, bypassing cloud free-tier SMTP port blocks (`25`, `465`, `587`).

### Infrastructure & Deployment
- **Docker (`n8nio/n8n`):** Containerized deployment for reproducible local-to-cloud parity.
- **Railway:** 24/7 cloud hosting with a **Persistent Volume** (`/home/node/.n8n`), public HTTPS domain, and timezone configuration (`Europe/Bucharest`).

---

## ✨ Key Features

- **Autonomous Daily Monitoring:** Runs automatically every day at `09:00` (`Europe/Bucharest`) via an n8n `Schedule Trigger`.
- **Product-Agnostic Tracking:** Reads target product URLs dynamically from Supabase—track any product from supported online stores by adding or removing rows in the database without modifying the workflow.
- **Tool-Using AI Agent (Gemini):**
  - **Supabase Tool:** Queries historical price records to compute historical lows and averages.
  - **Calculator Tool:** Performs exact currency and percentage difference calculations without LLM math hallucinations.
  - **Think Tool:** Forces an internal reasoning and self-review step before generating the final verdict (helping catch artificial price hikes followed by "discounts").
- **Guardrails & Stopping Rules:**
  - `Max Iterations` capped at `5` to prevent infinite reasoning loops.
  - Strict prompt constraints prevent the agent from fabricating trends when fewer than 2 historical data points exist.
  - Conditional routing skips AI execution completely when no price change is detected.
- **Cloud-Ready Email Delivery:** Uses the **Resend HTTP API** over HTTPS to reliably deliver formatted HTML briefs in cloud environments where outbound SMTP is restricted.

---

## 🏗️ Architecture

```mermaid
flowchart LR
    A[Schedule Trigger<br/>Daily 09:00] --> B[Supabase<br/>Fetch Products]
    B --> C[Loop Over Items]
    C --> D[Firecrawl API<br/>Scrape Product Page]
    D --> E[Gemini<br/>Extract Price & Details]
    E --> F[Supabase<br/>Compare & Log Price]
    F --> G{Price Changed?}
    G -- No --> C
    G -- Yes --> H[AI Agent<br/>Gemini + Supabase + Calculator + Think]
    H --> I[Resend API<br/>Send HTML Buying Brief]
    I --> C
