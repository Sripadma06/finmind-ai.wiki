# Welcome to the FinMind AI Documentation

FinMind AI is a full-stack personal finance and AI-driven advisory application. This wiki contains system design documents, environment configurations, and workflow guides.

---

## 📌 Project Overview
- **Repository Structure:** Monorepo containing `/frontend` and `/backend`
- **Frontend Stack:** React, Vite, Tailwind CSS (Deployed on Vercel)
- **Backend Stack:** Java 22, Spring Boot 3, Spring Data JPA, Flyway
- **Database:** PostgreSQL (Port 5433 / default 5432)
- **AI Engine:** Google Gemini API (`gemini-3.8-flash` primary with fallback routing)

---

## 📖 Wiki Contents

1. **Architecture & Design**
   - Separation of concerns between Vite React UI and Spring Boot REST API
   - Database schema migrations managed through Flyway

2. **API & AI Integration**
   - Endpoints for user balance, transaction tracking, and chat insights
   - Gemini service model-chain logic for high-demand resilience

3. **Development Setup**
   - Local database connection strings
   - Environment variable management (`GEMINI_API_KEY`)
   - Running Vite and Spring Boot concurrently

---

## 🚀 Quick Links
- [Main Repository Code](https://github.com/Sripadma06/finmind-ai)
- [Issue Tracker](https://github.com/Sripadma06/finmind-ai/issues)
- [Latest Release](https://github.com/Sripadma06/finmind-ai/releases)