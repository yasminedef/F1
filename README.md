# F1
Digital Museum — University Web Programming Project (PWEB)

> **First Web Programming Project (PWEB)** — Academic Year 2025–2026  
> A serverless Formula 1 digital museum built with vanilla HTML, CSS, and JavaScript.

---

## 📌 About the Project

**F1 Digital Museum** is a single-page application (SPA) that showcases the 2026 Formula 1 generation: cars, drivers, and race tickets. It was designed and developed as my **first university project in Web Programming (PWEB)**, with a strong focus on:

- Clean, luxury-inspired UI/UX (black, gold, and red palette)
- Pure **vanilla JavaScript** (no framework, no build step)
- **Serverless architecture** — no database required
- Client-side routing with hash navigation (`#home`, `#tickets`, `#car-1`, ...)
- Persistent data via `localStorage` and static JSON files
- Full admin dashboard (CRUD on cars and tickets)

The project originally used PHP + MySQL, then was **refactored to a serverless architecture** so it can be deployed for free on **Netlify** or **Vercel** — making it easy to share with teachers and classmates.

---

## 🎯 Features

### Public side
- 🏁 **Hero section** with background video and sound toggle
- 🚗 **Car gallery** — 9 Formula 1 cars (2026 season)
- 🔍 **Live search** by car name or team
- ⭐ **Favorites system** (requires login)
- 👨‍✈️ **Car detail page** — specs + 2 drivers per team
- 🎟️ **Race tickets** — 12 Grands Prix with stock management

### Authenticated users (clients)
- 🔐 **Login / Logout** (session stored in `localStorage`)
- 💰 **Balance management** (starting at $1500)
- 🛒 **Buy tickets** — balance is deducted, stock is decremented
- 📜 **Purchase history**

### Admin (`yas` / `yasadmin`)
- 📊 **Dashboard** — stats (cars, tickets, clients, revenue)
- 🚗 **Manage cars** — add / edit / delete
- 🎟️ **Manage tickets** — add / edit / delete
- 🔔 **Notifications** — low stock alerts, sold-out alerts

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| **Markup** | HTML5 |
| **Styling** | Pure CSS3 (custom properties, flexbox, grid, animations) |
| **Logic** | Vanilla JavaScript (ES2020+, async/await, fetch API) |
| **Data** | Static JSON files (`data/*.json`) |
| **Persistence** | `localStorage` (session, favorites, purchases, notifications) |
| **Routing** | Hash-based SPA router (`#home`, `#tickets`, `#car-1`, ...) |
| **Fonts** | Google Fonts — *Cormorant SC*, *Cormorant Garamond*, *Montserrat* |
| **Deployment** | Netlify / Vercel (100% static, no backend) |

> 💡 **Why serverless?**  
> The original project used PHP + MySQL. To make it easy to deploy and share without a server, everything was migrated to static JSON + `localStorage`. No database setup, no backend, no hosting cost.


