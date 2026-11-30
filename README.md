<h1 align="center">🏢 Resource Management Dashboard</h1>

<p align="center">
  An admin dashboard for managing shared facilities (conference rooms, labs, auditoriums) and their reservations.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Vue_3-4FC08D?style=for-the-badge&logo=vuedotjs&logoColor=white"/>
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white"/>
  <img src="https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white"/>
  <img src="https://img.shields.io/badge/JSON_Server-000000?style=for-the-badge&logo=json&logoColor=white"/>
</p>

> 🚧 **Status: in progress.** The project setup and mock API are ready, and the dashboard screens are being built.

---

## ✨ Planned Features

- 🔐 **Admin login / logout**
- 🏛️ **Facilities**: create, view, edit and delete rooms, labs and halls (type, capacity, location, image)
- 📅 **Reservations**: manage bookings, assign users and approve or reject requests
- 🗓️ **Calendar view**: see all reservations for a month at a glance
- 📊 **Utilization reports**: bookings, hours used and utilization rate per facility

## 🔌 Mock API

To develop the frontend without the real backend, the project ships with a **JSON Server** mock that mirrors the Laravel API routes:

| Endpoint | Description |
|---|---|
| `GET/POST /api/admin/facilities` | List / create facilities |
| `GET/PUT/DELETE /api/admin/facilities/:id` | Single facility |
| `GET/POST /api/admin/reservations` | List / create reservations |
| `GET/PUT/DELETE /api/admin/reservations/:id` | Single reservation |
| `GET /api/user` | Current user |

Sample data lives in `db.json` and route mapping in `routes.json`. The full backend API spec is in `document (2).json` (OpenAPI 3.1).

## 🚀 Getting Started

**Prerequisites:** Node.js 20.19+ or 22.12+

```bash
git clone https://github.com/abdozawi20-dot/Front-Dashbord.git
cd Front-Dashbord
npm install

# Terminal 1: start the mock API on http://localhost:3000
npm run server

# Terminal 2: start the dev server
npm run dev
```

| Script | What it does |
|---|---|
| `npm run dev` | Start the Vite dev server |
| `npm run server` | Start the JSON Server mock API |
| `npm run build` | Type-check and build for production |
| `npm run lint` | Lint and auto-fix with ESLint |

---

<p align="center">Built by <a href="https://github.com/abdozawi20-dot">Abdalrhman</a> · 📫 abdozawi20@gmail.com</p>
