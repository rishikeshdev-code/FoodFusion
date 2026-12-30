<div align="center">

# 🔥 FoodFusion

**Gourmet Food Ordering & Live Admin Database Portal**

[![Live Demo](https://img.shields.io/badge/Live_Demo-Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://food-fusion-delta.vercel.app/)
[![React 19](https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev/)
[![Vite](https://img.shields.io/badge/Bundler-Vite_6-646CFF?style=for-the-badge&logo=vite&logoColor=white)](https://vitejs.dev/)
[![MongoDB](https://img.shields.io/badge/Database-MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)](https://www.mongodb.com/)

</div>

---

## 📌 Overview

**FoodFusion** is a full-stack food ordering web application built with **React 19**, **Vite**, and a **Node.js / MongoDB** backend. It features a searchable gourmet catalog, smooth cart & 3D card checkout simulation, real-time OTP verification, and a server-authenticated Admin Database Portal.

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

## 🔐 Admin Portal Security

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

## 📄 License & Support

Licensed under the **MIT License**.  
⭐ **If you found FoodFusion helpful, consider giving this repo a star!**

## 👤 Author

**Rishikesh Dubey** — [@rishikeshdev-code](https://github.com/rishikeshdev-code)
