# Intelligent Calculator — Web (Frontend)

A responsive, dark-mode calculator web app built with **Next.js** and **TypeScript**. It has a standard calculator, a scientific mode, a natural-language "AI Assistant", calculation history and a live status page. All the maths is done by a separate FastAPI backend.

👉 The API lives in a separate repo: [intelligent-calculator-backend](https://github.com/prince-orji/intelligent-calculator-backend)

![Calculator screenshot](docs/screenshot.png)

---

## Features

- **Standard calculator** with brackets and operator precedence
- **Scientific mode** for advanced functions (square root, trigonometry and more)
- **AI Assistant**: type questions like `15% of 200`
- **History** of your calculations in the current session
- **Status page** showing whether the API is live, plus version information

## How it works

```
Browser  →  Next.js route handler (/api/proxy/*)  →  FastAPI backend
```

The browser only ever talks to the Next.js app. A server-side route handler forwards requests to the backend, so no secrets or backend addresses are exposed to the browser.

## Tech stack

- **Next.js** (App Router) and **TypeScript**
- **Vitest** for tests, **ESLint** for linting
- **Docker**, **Jenkins** and **Kubernetes** files for deployment

## Run it locally (macOS)

You need **Node.js 22+**, and the [backend](https://github.com/prince-orji/intelligent-calculator-backend) running on `http://localhost:8000`.

```bash
git clone https://github.com/prince-orji/intelligent-calculator-frontend.git
cd intelligent-calculator-frontend
npm install
cp .env.example .env.local
npm run dev
```

Then open **http://localhost:3000**.

Other commands:

```bash
npm test            # run tests
npm run typecheck   # check TypeScript types
npm run lint        # lint the code
npm run build       # production build
```

## What I changed

This project started as a class project and I am extending it:

- ✅ Got the full stack running locally and committed `package-lock.json` for reproducible installs.
- 🔜 **Planned:** fix how `%` behaves in the standard calculator (today `15%200` gives `0.0001497`).
- 🔜 **Planned:** connect the AI Assistant to a real LLM through the backend.

## Credits

Originally built as part of a [Blue Lambda University](https://github.com/Blue-Lambda-University) class project. Extended and maintained by **Rigwell J. Orji**.

Licensed under the MIT License. See [LICENSE](LICENSE).
