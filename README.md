<div align="center">
  <img src="my-app/public/img/nexus-logo.png" alt="NEXUS character mascot logo" width="96" />
  <h1>NEXUS</h1>
  <p><em>Awwwards-inspired interactive gaming showcase &amp; Full HD Game Discovery Hub.</em></p>

  [![Live Demo](https://img.shields.io/badge/Live_Demo-nexus--game--vault.vercel.app-EDFF66?style=for-the-badge&logo=vercel&logoColor=black)](https://nexus-game-vault.vercel.app)
  [![React](https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev/)
  [![Vite](https://img.shields.io/badge/Vite-8-646CFF?style=for-the-badge&logo=vite&logoColor=white)](https://vite.dev/)
  [![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3.4-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)

  [![GSAP](https://img.shields.io/badge/GSAP-ScrollTrigger-88CE02?style=for-the-badge&logo=greensock&logoColor=black)](https://gsap.com/)
  [![RAWG API](https://img.shields.io/badge/RAWG_API-Game_Database-DB2B2B?style=for-the-badge)](https://rawg.io/)
  [![IGDB API](https://img.shields.io/badge/IGDB_API-Serverless_Proxy-9146FF?style=for-the-badge&logo=twitch&logoColor=white)](https://www.igdb.com/)
  [![Vercel](https://img.shields.io/badge/Vercel-Deployed-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://vercel.com/)

  <br />

  [**Launch Live Demo →**](https://nexus-game-vault.vercel.app)
</div>

---

## Visual Showcase

### Hero — NEXUS Navbar & Vibrant Character Frame

![NEXUS hero section with the character mascot logo, neon character trailer frame, REDEFINE headline, and Watch Trailer button](docs/screenshots/hero.png)

*Trailer 04 in full color: the NEXUS character mascot logo, REDEFINE / GAMING headline, neon Watch Trailer CTA, and hero trailer switcher.*

### Game Vault — Full HD Discovery Grid

![NEXUS Game Vault showing the full top row of RAWG cards for Grand Theft Auto V, The Witcher 3, and Portal 2 with search, sort, and genre filters](docs/screenshots/game-vault.png)

*The complete top row of RAWG discovery cards — GTA V, The Witcher 3: Wild Hunt, and Portal 2 — with search, sorting, genre pills, and neon `#EDFF66` accents.*

### Game Dossier — Centered Theater Modal

![NEXUS Game Dossier modal for Cyberpunk 2077 showing a neon character screenshot, gallery arrows, Metacritic badge, and metadata](docs/screenshots/game-modal.png)

*Cyberpunk 2077 in the centered Game Dossier modal with gallery arrows (`‹` / `›`), neon screenshot artwork, Metacritic badge, release date, publishers, genres, and platforms.*

### NEXUS Vault — Personal Watchlist Drawer

![NEXUS Vault slide-over drawer showing Red Dead Redemption 2, Portal 2, and Grand Theft Auto V saved over the Game Vault grid](docs/screenshots/vault-drawer.png)

*The NEXUS Vault drawer with three colorful saved titles — Red Dead Redemption 2, Portal 2, and Grand Theft Auto V — over the dimmed Game Vault grid.*

---

## Key Features

- **Cinematic Motion & UI** — GSAP ScrollTrigger transitions, trapezoid hero morph, custom cursor, Cinema Mode trailer playback, and a Bento feature layout.
- **Game Vault (`#vault`)** — Powered by the RAWG API with Full HD 16:9 artwork, debounced search, genre filters, sorting, pagination, and 15-minute `sessionStorage` caching.
- **IGDB Top-Rated & Upcoming Feed** — Served through a Vercel serverless proxy (`/api/igdb`) that keeps Twitch/IGDB credentials completely server-side.
- **Game Dossier Modal** — Centered theater modal with an HD screenshot gallery, arrow/keyboard navigation, Metacritic score, release date, publishers, platforms, and synopsis.
- **NEXUS Vault (Personal Watchlist)** — Persistent slide-over drawer backed by `localStorage` for saving and managing favourite titles.

---

## Tech Stack & Architecture

| Layer | Stack |
| --- | --- |
| **Frontend** | React, Vite, React Icons, Oxlint |
| **Motion & Styling** | Tailwind CSS, GSAP + ScrollTrigger, custom display typography, responsive Bento layout |
| **APIs & Serverless Proxy** | RAWG API (client discovery feed), IGDB API via `/api/igdb` serverless function (Twitch OAuth kept server-side) |
| **Hosting & CI** | Vercel Production + Preview deployments with PR checks, `sessionStorage` 15-min API cache, `localStorage` watchlist |

---

## Project Structure

```text
.
├── docs/
│   └── screenshots/              # Live Retina 2x captures (hero, vault, modal, drawer)
├── my-app/
│   ├── api/
│   │   └── igdb.js               # Vercel serverless IGDB proxy (/api/igdb)
│   ├── public/
│   │   └── img/
│   │       └── nexus-logo.png    # NEXUS character mascot logo
│   ├── src/
│   │   ├── components/           # Hero, Navbar, GameVault, GameDetailModal, VaultDrawer...
│   │   ├── hooks/                # useVault (localStorage watchlist)
│   │   ├── services/             # rawgApi.js, igdbApi.js
│   │   └── utils/
│   ├── .env.example              # Placeholder environment variables
│   ├── package.json
│   └── vite.config.js
└── README.md
```

---

## Local Development Setup

```bash
git clone https://github.com/codewithvishuuu/zentry-loot-radar.git
cd zentry-loot-radar/my-app
npm install
cp .env.example .env
```

> **Windows PowerShell:** use `Copy-Item .env.example .env` instead of `cp`.

Open `.env` and add your own API keys (placeholders only):

```env
VITE_RAWG_API_KEY=your_rawg_api_key_here
IGDB_CLIENT_ID=your_igdb_client_id_here
IGDB_CLIENT_SECRET=your_igdb_client_secret_here
```

Then start the dev server:

```bash
npm run dev
```

Open **http://localhost:5173/** and scroll to `#vault`.

| Command | Description |
| --- | --- |
| `npm run dev` | Start the Vite dev server |
| `npm run build` | Production build to `dist/` |
| `npm run preview` | Preview the production build |
| `npm run lint` | Lint with Oxlint |

---

## Security & Attribution

- `.env` is git-ignored and never committed; `.env.example` contains placeholders only.
- IGDB credentials (`IGDB_CLIENT_ID`, `IGDB_CLIENT_SECRET`) are read only by the `/api/igdb` server-side proxy and remain server-side on Vercel — they are never bundled into the client.
- `VITE_RAWG_API_KEY` is used by the client for direct RAWG requests; configure your RAWG key restrictions in the RAWG dashboard for production use.

Game data and artwork powered by [RAWG](https://rawg.io/). Top-rated and upcoming feeds powered by [IGDB](https://www.igdb.com/).

---

## Author

**Vishal Kumar**

- GitHub: [@codewithvishuuu](https://github.com/codewithvishuuu)
- Live Demo: [nexus-game-vault.vercel.app](https://nexus-game-vault.vercel.app)
