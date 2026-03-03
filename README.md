# GoalSetter

GoalSetter is a lightweight goal tracking web app for creating goals, setting due dates, and tracking progress.

## Stack
- React + TypeScript (Vite)
- Local persistence via `localStorage`
- Tests: Vitest

## Run locally

```bash
npm install
npm run dev
```

## Build

```bash
npm run build
npm run preview
```

## Docker

```bash
docker build -t goalsetter .
docker run --rm -p 5175:5175 goalsetter
```
