<!-- Animated Header Banner -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:162c42,100:2b5466&height=175&section=header&text=Nguyen%20Hai%20Vinh&fontSize=42&fontColor=ffffff&fontAlignY=38&animation=fadeIn&desc=Ho%20Chi%20Minh%20City,%20Vietnam&descSize=16&descColor=e6bf73&descAlignY=63" width="100%" alt="Nguyen Hai Vinh" />
</p>

<!-- Animated Typing Subtitle -->
<p align="center">
  <a href="https://github.com/VNH-TMS">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=18&duration=3200&pause=1000&color=C99432&center=true&vCenter=true&width=680&lines=Software+Developer+%C2%B7+Backend+%26+Fullstack+Systems;Microservices+%C2%B7+NestJS+11+%C2%B7+Next.js+14+%C2%B7+PostgreSQL+16;Keycloak+OIDC%2FSSO+%C2%B7+Redis+Pub%2FSub+%C2%B7+AES-256-GCM;Docker+Compose+%C2%B7+Nginx+%C2%B7+Cloudflare+Tunnel+%C2%B7+PWA+Push" alt="Typing SVG" />
  </a>
</p>

<p align="center">
  I design, build, and deploy secure, production-ready web systems end-to-end — from <strong>microservices architecture</strong> and <strong>PostgreSQL concurrency control</strong> to <strong>real-time collaboration</strong> and <strong>Docker/Linux deployment</strong>.
</p>

---

## Featured System — [VNH-TMS](https://github.com/VNH-TMS)

A live production distributed task management and real-time collaboration platform (**7 microservices · 5 PostgreSQL 16 databases · Ubuntu 24.04 + Docker Compose + Cloudflare Tunnel**).

- **Links:** [VNH-TMS Organization](https://github.com/VNH-TMS) · [EN / VI Documentation](https://github.com/VNH-TMS/tms-documentation)
- **Engineering Highlights:**
  - **Kanban Optimization (`?slim=1`):** Reduced payload by **97.31%** (`133.8 KB → 3.6 KB`) and latency from **`284 ms → 57 ms`**.
  - **Security:** **Keycloak 26.6** OIDC/SSO (24h sessions, RBAC), internal secret guards, and **AES-256-GCM** encrypted chat media & voice messages (max `25 MB`) served exclusively via JWT + membership streaming checks.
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

<p align="center">
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" />
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" />
  <img src="https://img.shields.io/badge/Next.js%2014-000000?style=for-the-badge&logo=nextdotjs&logoColor=white" />
  <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" />
  <img src="https://img.shields.io/badge/NestJS-E0234E?style=for-the-badge&logo=nestjs&logoColor=white" />
  <img src="https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white" />
  <img src="https://img.shields.io/badge/Prisma-2D3748?style=for-the-badge&logo=prisma&logoColor=white" />
  <img src="https://img.shields.io/badge/PostgreSQL%2016-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" />
  <img src="https://img.shields.io/badge/Redis%207-DC382D?style=for-the-badge&logo=redis&logoColor=white" />
  <img src="https://img.shields.io/badge/Socket.IO-010101?style=for-the-badge&logo=socketdotio&logoColor=white" />
  <img src="https://img.shields.io/badge/Keycloak%2026-4D4D4D?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" />
  <img src="https://img.shields.io/badge/Nginx-009639?style=for-the-badge&logo=nginx&logoColor=white" />
  <img src="https://img.shields.io/badge/Cloudflare%20Tunnel-F38020?style=for-the-badge&logo=cloudflare&logoColor=white" />
  <img src="https://img.shields.io/badge/Ubuntu%2024.04-E95420?style=for-the-badge&logo=ubuntu&logoColor=white" />
  <img src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white" />
</p>

---

## Other Projects

- **Phone Case E-commerce Website** — Full-stack store with online payment, cart, order tracking, and RBAC admin panel (`React`, `Redux`, `Node.js`, `JWT`, `SQL`) · [Frontend](https://github.com/haivinhh/haivinh_fe_lvtn) · [Backend](https://github.com/haivinhh/BE_LVTN)
- **Face Recognition Login (Haar Cascade)** — Facial-recognition login prototype using Python, OpenCV, and Haar Cascade Classifier · [Repository](https://github.com/haivinhh/login-with-face-recognition-cascade)

---

## GitHub Activity

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=haivinhh&show_icons=true&hide_border=true&bg_color=162c42&title_color=e6bf73&icon_color=c99432&text_color=e6edf3" height="165" alt="GitHub Stats" />
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=haivinhh&layout=compact&hide_border=true&bg_color=162c42&title_color=e6bf73&text_color=e6edf3" height="165" alt="Top Languages" />
</p>

<p align="center">
  <img src="https://streak-stats.demolab.com/?user=haivinhh&background=162c42&border=2b5466&stroke=2b5466&ring=c99432&fire=e6bf73&currStreakLabel=e6bf73&sideLabels=d6e2ec&currStreakNum=ffffff&sideNums=ffffff&dates=9eb4c4" alt="GitHub Streak" />
</p>

<!-- Animated Wave Footer -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:2b5466,100:162c42&height=90&section=footer" width="100%" alt="Footer" />
</p>
