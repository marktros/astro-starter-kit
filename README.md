# Astro Starter Kit

A small static site built with [Astro](https://astro.build). No CMS, no API keys, no environment
variables — everything it renders lives in this project.

## Getting started

```bash
npm install
npm run dev
```

The site runs at `http://localhost:4321`.

## Project structure

- `src/pages` — one file per page. `index.astro` is the homepage.
- `src/layouts/Layout.astro` — the shared shell: header, footer, and `<head>`.
- `src/styles/global.css` — site-wide styles and design tokens.
- `public` — files served as-is, such as images and favicons.

## Commands

| Command           | What it does                           |
| ----------------- | -------------------------------------- |
| `npm run dev`     | Start the local dev server             |
| `npm run build`   | Type-check and build to `dist/`        |
| `npm run preview` | Preview the built site locally         |
| `npm run format`  | Format the project with Prettier       |
