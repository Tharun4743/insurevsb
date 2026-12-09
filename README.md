# insurevsb — Telematics & IoT Usage-Based Auto Insurance Platform

[![React](https://img.shields.io/badge/Frontend-React_%2B_Vite_%2B_Tailwind-61DAFB?style=flat-square&logo=react&logoColor=black)](https://react.dev/)
[![Express](https://img.shields.io/badge/Backend-TypeScript_%2B_Express-000000?style=flat-square&logo=express&logoColor=white)](https://expressjs.com/)
[![Supabase](https://img.shields.io/badge/Database-Supabase-3ECF8E?style=flat-square&logo=supabase&logoColor=white)](https://supabase.com/)

A **telematics and IoT usage-based driving insurance** platform (`INSURE – Smarter Driving. Fairer Insurance.`) pairing a **TypeScript + Express + Supabase** backend (`backend/`), a **React + Vite + Tailwind** frontend (`frontend/`), and Wokwi IoT simulations (`iot/wokwi/`).

---

## ⚙️ Technical Approach & System Architecture

```mermaid
graph TD
    IoT["IoT Telematics (iot/wokwi/)"] --> Backend["TypeScript + Express API (backend/)"]
    Frontend["React + Vite + Tailwind (frontend/)"] --> Backend
    Backend --> Supabase[("Supabase PostgreSQL")]
```

---

## 🔒 License

Governed by [LICENSE.md](LICENSE.md). • [Technical Report](REPORT.pdf)
