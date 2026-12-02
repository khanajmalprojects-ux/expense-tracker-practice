# AGENTS.md

## Project

React 19 + Vite 7 single-page app in plain JavaScript (no TypeScript), no router, no backend, no persistence. All state lives in `useState` in `src/App.jsx` and resets on reload. This is the `expense-tracker-starter` repo used in Mosh's Claude Code course.

The README states the app **intentionally has a bug, poor UI, and messy code** so the course can fix them. Known defects are not accidents — confirm before "repairing" them:

- Amounts are numbers now (fixed); keep them numeric — `reduce((sum, t) => sum + t.amount, 0)` silently concatenates strings into `"05000..."`.
- "Freelance Work" is recorded as an expense.
- There is no delete button; `.delete-btn` in `App.css` is dead CSS.
- Filters are combined correctly, but nothing is persisted.

## Commands

- `npm run dev` — Vite dev server at http://localhost:5173 (no `--host`, LAN access off).
- `npm run build` — production build into `dist/` (gitignored).
- `npm run lint` — ESLint flat config; currently passes clean.
- Focused lint: `npx.cmd eslint src/App.jsx` (plain `npx` hits the blocked `npx.ps1`; verified exit 0).
- There is **no test runner and no typecheck** script; don't invent one.

## Layout

- Entry chain: `index.html` → `src/main.jsx` (StrictMode root) → `src/App.jsx`.
- `src/App.jsx` contains all logic: form, filters, summary math, table. `src/App.css` holds every component style; `src/index.css` is only the global reset.
- `vite.config.js` is stock (`@vitejs/plugin-react`). `eslint.config.js` layers `js.recommended` + `react-hooks` flat recommended + `react-refresh/vite`, and ignores unused vars matching `^[A-Z_]`.
- `package-lock.json` is committed — keep it updated with `npm install`, don't delete it.

## Environment quirks (this Windows machine)

- The shell is Windows PowerShell 5.1, where `npm.ps1` is blocked by execution policy. Call `npm.cmd` instead (`& "C:\Program Files\nodejs\npm.cmd" run dev`), or run `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` once.
- Git is installed at `C:\Program Files\Git\cmd\git.exe` but is missing from the PATH of already-open shells. Refresh it first:
  `$env:Path = [Environment]::GetEnvironmentVariable("Path","Machine") + ";" + [Environment]::GetEnvironmentVariable("Path","User")`
- `origin` is `https://github.com/mosh-hamedani/expense-tracker-starter.git`, branch `main`, tracking `origin/main`.
