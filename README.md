# Next.js Project

This is a [Next.js](https://nextjs.org) application bootstrapped with [`create-next-app`](https://nextjs.org/docs/pages/api-reference/create-next-app).  
It includes a basic project structure with example pages, API routes, and font optimization using [`next/font`](https://nextjs.org/docs/pages/building-your-application/optimizing/fonts).

---

## 📂 Project Structure

├── pages/
│ ├── index.tsx # Main landing page
│ ├── api/
│ │ └── hello.ts # Example API route
├── public/ # Static assets (images, icons, etc.)
├── styles/ # Global styles and CSS modules
├── package.json # Project dependencies and scripts
├── next.config.js # Next.js configuration file


- **`pages/`** – Contains all route-based components.
- **`pages/api/`** – Contains serverless functions mapped to `/api/*`.
- **`public/`** – Stores static files served directly.
- **`styles/`** – Contains global styles and component-level CSS Modules.

---

## 🚀 Getting Started

### 1. Install Dependencies
```bash
npm install
# or
yarn install
# or
pnpm install
# or
bun install

npm run dev
# or
yarn dev
# or
pnpm dev
# or
bun dev
