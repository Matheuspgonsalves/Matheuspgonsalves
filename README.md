<h1>Hi, I'm Matheus 👋</h1>

**Backend developer** building APIs, integrations and conversational applications with **Node.js and TypeScript** — and designing **AI agent workflows** that make that work faster and safer.

📍 Rio de Janeiro, Brazil · 🎓 Computer Science @ Centro Universitário UNA 2027

---

## What I'm working on

- **Building my own company, [Opecode](https://opecode.com.br/)**: two AI-first products, specified, built, tested and audited with **Claude Code** as my main engineering partner, using spec-driven development (specs, architecture principles and acceptance criteria checked mechanically against the code). Both are private for now and launching on the web soon.
- **AI inside the products, not just in the workflow**: conversational agents on WhatsApp and in the web app, **MCP** servers so users can plug in their own AI (Claude, ChatGPT, Gemini), and **Jev** for fast, typed decisions on top of the data.
- **Conversational applications for large companies** (healthcare, corporate benefits, fitness) on the **Blip** platform: chatbot flows, Script V2 (JavaScript), and their integrations with REST APIs, CRMs and internal systems.
- **Backend services and integrations** in **Node.js, TypeScript and Firebase**, plus maintenance of **C#/.NET** APIs running on client infrastructure.

## Featured projects — Opecode

[**Opecode**](https://opecode.com.br/) is the company I'm building: software for small businesses and everyday life, with AI at the core. painel-bots and FaseFit are its first two products.

[![Opecode](https://img.shields.io/badge/Site-opecode.com.br-111111?style=for-the-badge)](https://opecode.com.br/)
[![Instagram](https://img.shields.io/badge/Instagram-@opecode.app-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://www.instagram.com/opecode.app/)

> 🔒 Both repositories are private while in development. Links coming with the public launch.

### 🦷 painel-bots — WhatsApp assistant + management panel for small businesses

Clinics and small businesses lose appointments every night when patients message on WhatsApp after hours. **painel-bots** answers them 24/7 and hands the front desk a ready-to-work queue in the morning.

- **AI bot on WhatsApp** (n8n + LLM with fallback model): answers questions about services, prices and opening hours from each business's own data, books evaluations and flags leads that need a human callback.
- **Multi-tenant admin panel**: schedule and availability, kanban of appointments, live chat with takeover, customers and pre-registrations (LGPD-aware: no health data, masked CPF), pricing and quotes, payments and cash flow, commissions, reports with COGS and margins, inventory.
- **Next with AI**: an **MCP** server so the business owner can query and operate the panel from their own AI assistant, and **Jev** to classify conversations and prioritize leads.
- **Engineering**: 50+ features specified and audited spec-driven, a constitution of 40+ architecture principles enforced by guardrail scripts on pre-push and CI.

`Node.js` `TypeScript` `Express 5` `Prisma 7` `PostgreSQL` `React 19` `Tailwind 4` `n8n` `WhatsApp Cloud API` `Docker` `Vitest` `Cloudflare`

### 🥗 FaseFit — diet and body tracking focused on your phase (cut / bulk)

A food and body tracker in the spirit of MyFitnessPal, built around the current **phase**, daily adherence and body evolution — where logging is just **talking to an AI**.

- **AI food logging**: describe (or photograph) what you ate; a model extracts the foods, matches them against your food bank and the **TACO** table, and drops everything into a **review queue** — nothing is saved until you approve.
- **One agent, four channels**: your own AI (copy-paste prompt), chat on the site, **WhatsApp** (text, audio or photo throughout the day) and **MCP**, so Claude or ChatGPT can log meals and answer *"how much protein is left today?"* or *"how was my week?"*.
- **Insights with Jev**: code detects patterns (e.g. *"Tuesdays cost you 380 kcal"*), **Jev** decides if it matters and the likely cause, and templates write the message — no number is ever invented by the AI.
- **Under the hood**: calculated TDEE, activities and micronutrients, meal plans and shopping lists, heatmap of green days, automatic day closing, pure business rules with tests.

`TypeScript` `Fastify` `Prisma` `PostgreSQL` `Zod` `React` `Vite` `TanStack Query` `MCP` `Claude API` `n8n` `WhatsApp`

## Tech stack

**Languages**<br>
![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![C#](https://img.shields.io/badge/C%23-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-336791?style=for-the-badge&logo=postgresql&logoColor=white)

**Backend**<br>
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=for-the-badge&logo=express&logoColor=white)
![NestJS](https://img.shields.io/badge/NestJS-E0234E?style=for-the-badge&logo=nestjs&logoColor=white)
![.NET](https://img.shields.io/badge/.NET-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=for-the-badge&logo=prisma&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white)

**Data**<br>
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=for-the-badge&logo=firebase&logoColor=black)
![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white)

**Infra & automation**<br>
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonwebservices&logoColor=white)
![n8n](https://img.shields.io/badge/n8n-EA4B71?style=for-the-badge&logo=n8n&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![Postman](https://img.shields.io/badge/Postman-FF6C37?style=for-the-badge&logo=postman&logoColor=white)

**AI & conversational**<br>
![Blip](https://img.shields.io/badge/Blip-Chatbots-1968F0?style=for-the-badge)
![LLM Agents](https://img.shields.io/badge/LLM-Agents_%26_Skills-6E40C9?style=for-the-badge)
![Claude Code](https://img.shields.io/badge/Claude_Code-D97757?style=for-the-badge&logo=claude&logoColor=white)
![MCP](https://img.shields.io/badge/MCP-Model_Context_Protocol-111111?style=for-the-badge)
![Spec-Driven Development](https://img.shields.io/badge/Spec--Driven-Development-0A7E8C?style=for-the-badge)
![WhatsApp Flows](https://img.shields.io/badge/WhatsApp-Flows-25D366?style=for-the-badge&logo=whatsapp&logoColor=white)

## Highlights

- 🏆 Winner — Hackathon Startup da Quebrada (2024)
- 👨‍🏫 Programming Logic instructor — IFMG

## Languages

Portuguese (native) · English (intermediate)

## Find me

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/matheuspereiragonsalves/)
[![Portfolio](https://img.shields.io/badge/Portfolio-matheuspg.com.br-111111?style=for-the-badge)](https://matheuspg.com.br/)
[![Opecode](https://img.shields.io/badge/Opecode-opecode.com.br-111111?style=for-the-badge)](https://opecode.com.br/)
[![Instagram](https://img.shields.io/badge/Instagram-@opecode.app-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://www.instagram.com/opecode.app/)
[![LeetCode user MatheusPg](https://img.shields.io/badge/dynamic/json?style=for-the-badge&labelColor=black&color=%23ffa116&label=Solved&query=solvedOverTotal&url=https%3A%2F%2Fleetcode-badge.vercel.app%2Fapi%2Fusers%2FMatheusPg&logo=leetcode&logoColor=yellow)](https://leetcode.com/MatheusPg/)

## Stats

<div align="center">
  <img src="https://github-stats-extended.vercel.app/api?username=Matheuspgonsalves&hide_title=false&hide_rank=false&show_icons=true&include_all_commits=true&count_private=true&disable_animations=false&theme=dracula&locale=en&hide_border=false&order=1" height="150" alt="stats graph" />
  <img src="https://github-stats-extended.vercel.app/api/top-langs/?username=Matheuspgonsalves&layout=compact&theme=dracula&hide_border=false" height="150" alt="languages graph" />
  <img src="https://streak-stats.demolab.com?user=Matheuspgonsalves&locale=en&mode=daily&theme=dracula&hide_border=false&border_radius=5&order=3" height="150" alt="streak graph" />
</div>
