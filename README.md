# Wild Oasis 🌿

A lightweight React + Vite admin-style demo app for checking in/out guests and managing cabins. Built with React 19, Vite, and styled-components.

## Quick highlights

- React 19 + Vite app
- Styling with styled-components
- ESLint-enabled dev setup
- Organized features: bookings, cabins, users, dashboard, settings

---

## Table of contents

- ✨ Project status
- 🚀 Getting started
- 🧭 Repo structure
- 🛠 Available scripts
- 🧪 Notes for development
- 📦 Dependencies
- 🙋 Contributing
- 📝 License & credits

---

## ✨ Project status

This is a starter/admin demo project (private project). It’s ready for development and local testing. Production deployment guidance is included below.

---

## 🚀 Getting started

Prerequisites

- Node.js (LTS recommended)
- pnpm (preferred; npm/yarn will work but examples use pnpm)
- Git (optional)

Install dependencies

```bash
# using pnpm (recommended, repo contains pnpm-lock.yaml)
pnpm install

# or using npm
npm install

# or using yarn
yarn install
```

Run the dev server (hot reloading)

```bash
pnpm dev
# or
npm run dev
# or
yarn dev
```

Open http://localhost:5173 (Vite's default) and you'll see the app.

Build for production

```bash
pnpm build
# preview production build locally
pnpm preview
```

Run linting

```bash
pnpm lint
```

---

## 🧭 Repo structure (key files)

You can expand this for contributors — here's a concise map of the most relevant files/folders:

- /src
  - App.jsx — main app entry UI (example usage of styled-components)
  - main.jsx — React entry
  - styles/globalstyles.js, index.css — styling and global styles
  - features/ — app domains (authentication, bookings, cabins, dashboard, settings)
  - pages/ — route pages (Login, Bookings, Cabins, Dashboard, Settings, Users)
  - ui/ — shared UI components (Button, Input, Table, Modal, etc.)
  - services/ — API helpers (apiBookings.js, apiSettings.js)
  - hooks/ — custom hooks

Top-level configs

- package.json (project name: wild-oasis, scripts)
- pnpm-lock.yaml (lockfile — pnpm used)
- vite.config.js (Vite configuration)
- eslint.config.js (linting rules)

---

## 🛠 Available scripts (defined in package.json)

- pnpm dev — start Vite dev server
- pnpm build — create a production build
- pnpm preview — locally preview the build
- pnpm lint — run ESLint

(Replace `pnpm` with `npm run` or `yarn` if you prefer those package managers)

---

## 🧪 Notes for development

- The project uses styled-components v6 for component-scoped styling.
- Linting is set up — fix issues proactively to maintain code quality.
- Routes and feature components are grouped inside `src/features` and `src/pages` for clarity.
- If adding environment variables, use a `.env` file and document required keys in this README.

---

## 💡 Suggested improvements

- Add tests (Jest / React Testing Library) and a CI pipeline (GitHub Actions, etc.)
- Add TypeScript to enable type-aware linting and better DX (there are @types dependencies already)
- Add a short CONTRIBUTING.md and CODE_OF_CONDUCT.md for open-source collaboration
- Add a license file (e.g., MIT) if you plan to make the repo public

---

## 🙋 Contributing

If you'd like to collaborate:

1. Fork the project
2. Create a branch (feature/_ or fix/_)
3. Add tests (if applicable), implement the feature, and run linting
4. Open a pull request with a clear description

---

## 📝 License & credits

Currently private — add a license if you intend to share this publicly (MIT is common for open-source projects).

---

If you'd like, I can also add a LICENSE, CONTRIBUTING.md, or a simple CI workflow next — which would you prefer I do now?
