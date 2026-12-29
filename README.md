# Hi, I'm Nguyen Hai Vinh

**Software Developer · Backend & Fullstack Systems**  
Ho Chi Minh City, Vietnam · [haivinh555@gmail.com](mailto:haivinh555@gmail.com)

I design, build, and deploy secure, production-ready web systems end-to-end — from **microservices architecture** and **PostgreSQL concurrency control** to **real-time collaboration** and **Docker/Linux deployment**.

---

## Featured System — [VNH-TMS](https://github.com/VNH-TMS)

A live production distributed task management and real-time collaboration platform (**7 microservices · 5 PostgreSQL 16 databases · Ubuntu 24.04 + Docker Compose + Cloudflare Tunnel**).

- **Architecture:** [VNH-TMS Organization](https://github.com/VNH-TMS) · [EN / VI Documentation](https://github.com/VNH-TMS/tms-documentation)
- **Key Highlights:**
  - **Kanban Optimization (`?slim=1`):** Reduced payload by **97.31%** (`133.8 KB → 3.6 KB`) and response time from **`284 ms → 57 ms`**.
  - **Security:** **Keycloak 26.6** OIDC/SSO (24h sessions, RBAC), internal secret guards, and **AES-256-GCM** encrypted chat media & voice messages (max `25 MB`) with strict JWT + membership streaming checks.
  - **Concurrency & Sync:** PostgreSQL `pg_advisory_xact_lock` for 1-1 DM deduplication, atomic `updateMany` invitation claims, and **Redis 7 Pub/Sub** with a 15-minute reconciliation cron.
  - **Mobile PWA Web Push:** Free **RFC 8292 VAPID** push delivery (iOS 16.4+, Android, Desktop) with deep-linking, per-room mute + `@mention` override, and logout unsubscribe/login rebind safeguards.

### Core Services

| Service | Focus |
| :--- | :--- |
| **[tms-client](https://github.com/VNH-TMS/tms-client)** | Next.js 14 App Router, BFF routes, Kanban, Chat/Voice UI, PWA Web Push |
| **[tms-admin](https://github.com/VNH-TMS/tms-admin)** | Enterprise admin console (RBAC hierarchy, group rescue, audit logs) |
| **[tms-gateway](https://github.com/VNH-TMS/tms-gateway)** | Nginx `1.27-alpine` HTTP/WebSocket gateway behind Cloudflare Tunnel |
| **[tms-task](https://github.com/VNH-TMS/tms-task)** | NestJS 11, Prisma 7, 3-tier tasks, Kanban `?slim=1`, Excel bulk import |
| **[tms-group](https://github.com/VNH-TMS/tms-group)** | Groups, atomic invitations, ownership transfer, Redis event publisher |
| **[tms-chat](https://github.com/VNH-TMS/tms-chat)** | Socket.IO real-time messaging, encrypted attachments & voice, `@mention` |
| **[tms-notification](https://github.com/VNH-TMS/tms-notification)** | Notification persistence, Socket.IO, VAPID Web Push & deep-link routing |

---

## Tech Stack

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Next.js](https://img.shields.io/badge/Next.js%2014-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![NestJS](https://img.shields.io/badge/NestJS-E0234E?style=flat-square&logo=nestjs&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=flat-square&logo=prisma&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL%2016-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis%207-DC382D?style=flat-square&logo=redis&logoColor=white)
![Socket.IO](https://img.shields.io/badge/Socket.IO-010101?style=flat-square&logo=socketdotio&logoColor=white)
![Keycloak](https://img.shields.io/badge/Keycloak%2026-4D4D4D?style=flat-square)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=flat-square&logo=nginx&logoColor=white)
![Cloudflare](https://img.shields.io/badge/Cloudflare%20Tunnel-F38020?style=flat-square&logo=cloudflare&logoColor=white)
![Ubuntu](https://img.shields.io/badge/Ubuntu%2024.04-E95420?style=flat-square&logo=ubuntu&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

---

## Other Projects

- **Phone Case E-commerce Website** — Full-stack store with online payment, cart, order tracking, and RBAC admin panel (`React`, `Redux`, `Node.js`, `JWT`, `SQL`) · [Frontend](https://github.com/haivinhh/haivinh_fe_lvtn) · [Backend](https://github.com/haivinhh/BE_LVTN)
- **Face Recognition Login (Haar Cascade)** — Facial-recognition login prototype using Python, OpenCV, and Haar Cascade Classifier · [Repository](https://github.com/haivinhh/login-with-face-recognition-cascade)

---

## GitHub Activity

![haivinhh's GitHub Stats](https://github-readme-stats.vercel.app/api?username=haivinhh&show_icons=true&hide_border=true&title_color=162c42&icon_color=c99432&text_color=243038)

