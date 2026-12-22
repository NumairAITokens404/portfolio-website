# Numair — Developer Portfolio

A personal portfolio presenting Numair's projects, technical skills, and contact information. Built with React 19, TypeScript, Vite, and Tailwind CSS 4.

## Features

- Animated introduction with rotating role text.
- Project cards with technology tags, screenshots, source links, and demos.
- Frontend and backend skill sections.
- Light/dark theme toggle and responsive mobile navigation.
- Contact details and a styled contact form.

The contact form currently displays a local confirmation and resets its fields. Connect an email delivery service before relying on it for enquiries.

## Run locally

Use Node.js 22 LTS and pnpm. The repository records pnpm 10.4.1 and includes a pnpm lockfile and Wouter patch.

```bash
git clone https://github.com/NumairAITokens404/portfolio-website.git
cd portfolio-website
pnpm install
pnpm dev
```

Open [http://localhost:3000](http://localhost:3000). The development script may stop an existing Vite process using port 3000.

## Commands

| Command | Purpose |
| --- | --- |
| `pnpm dev` | Start Vite on port 3000 |
| `pnpm check` | TypeScript checks |
| `pnpm build` | Build the client and bundle the Express server |
| `pnpm preview` | Preview the client build |
| `pnpm start` | Serve the production build with Express |
| `pnpm format` | Format with Prettier |

## Customize and deploy

Update projects, skills, biography, and contact links in `client/src/pages/Home.tsx`. Add matching images under `client/public/` and edit styles in `client/src/index.css`.

For static hosting, build with `pnpm build`, publish `dist/public/`, and configure an SPA fallback to `index.html`. For a Node host, run `pnpm start` after building; `server/index.ts` reads `PORT`. The portfolio requires no database.
