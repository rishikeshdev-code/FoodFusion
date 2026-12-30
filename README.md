<div align="center">

<img src="./docs/social-preview.png" width="100%" alt="FoodFusion Banner" />

<br/><br/>

# 🔥 FoodFusion

**Gourmet Food Ordering & Live Admin Database Portal**

[![Live Demo](https://img.shields.io/badge/Live_Demo-Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://food-fusion-delta.vercel.app/)
[![React 19](https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev/)
[![CI](https://img.shields.io/github/actions/workflow/status/rishikeshdev-code/FoodFusion/ci.yml?style=for-the-badge&label=CI)](https://github.com/rishikeshdev-code/FoodFusion/actions)
[![License: MIT](https://img.shields.io/badge/License-MIT-34D399?style=for-the-badge)](./LICENSE)

</div>

---

## 📌 Overview

**FoodFusion** is a full-stack food ordering web application built with **React 19**, **Vite 6**, and a **Node.js / MongoDB** backend. It features a searchable gourmet catalog, smooth cart & 3D card checkout simulation, real-time OTP verification, and a server-authenticated Admin Database Portal.

- **Live Deployment:** https://food-fusion-delta.vercel.app/
- **GitHub Pages Mirror:** https://rishikeshdev-code.github.io/FoodFusion

---

## ✨ Key Features

- **Gourmet Food Catalog:** Instant search, category filtering, and sorting by price or rating.
- **Direct Buy & Cart Flow:** Interactive cart management and 3D card payment simulation with live order creation.
- **Real-Time OTP Verification:** Adds an extra verification step during checkout.
- **Protected Admin Database Portal:** Server-side authenticated dashboard (`?admin=true`) for managing registered users and orders.
- **Multi-Platform Ready:** Configured for Vercel, Netlify (`netlify.toml`), and GitHub Pages (`gh-pages`).

---

## 🧰 Tech Stack & Architecture

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | React 19, Vite 6, Modern CSS |
| **Backend & Data** | Node.js, MongoDB (`connect-mongo`) |
| **Hosting** | Vercel, Netlify, GitHub Pages |

```text
FoodFusion/
├── src/              # React 19 UI components, catalog & checkout flow
├── backend/          # Node.js API server & seedFoods.js script
├── public/           # Static assets
├── docs/             # Project banner & documentation assets
├── vite.config.js
└── netlify.toml
```

---

## 🔐 Admin Portal Security & Environment

| Variable | Description | Required |
| :--- | :--- | :---: |
| `MONGO_URI` | MongoDB connection string for orders & users | Yes |
| `ADMIN_SECRET` | Server-side secret for Admin Database Portal | Yes |

- Admin access is verified **server-side** using private environment variables.
- Sensitive credentials are never stored in frontend bundles, source code, or documentation.

---

## 🚀 Local Setup

```bash
# 1. Clone the repository
git clone https://github.com/rishikeshdev-code/FoodFusion.git
cd FoodFusion

# 2. Install dependencies
npm install

# 3. Seed sample food items (optional)
npm run seed

# 4. Run frontend + backend concurrently
npm run dev
```

---

## 🤝 Contributing, Security & License

- Read [CONTRIBUTING.md](./CONTRIBUTING.md) for guidelines on submitting issues and pull requests.
- See [SECURITY.md](./SECURITY.md) for reporting vulnerabilities responsibly.
- Covered by our [Code of Conduct](./CODE_OF_CONDUCT.md) and licensed under the [MIT License](./LICENSE).

⭐ **If you found FoodFusion helpful, consider giving this repo a star!**

## 👤 Author

**Rishikesh Dubey** — [@rishikeshdev-code](https://github.com/rishikeshdev-code)
