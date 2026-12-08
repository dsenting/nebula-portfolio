# Nebula Studio — Denniel Marth D. Enraca

Personal developer portfolio for **Denniel Marth D. Enraca** — Full-Stack Web Developer and BS Information Systems student (Class of 2028) at De La Salle–College of Saint Benilde.

Built as a zero-dependency, single-file static site (`index.html`) designed for instant deployment on **Vercel** or **GitHub Pages** with no build pipeline required.

## Features

- **Deep-Space Nebula & Starfield Canvas** — Interactive `<canvas>` aurora and twinkling starfield backdrop with smooth glassmorphism surfaces and reduced-motion support.
- **3D-Tilting Developer Card** — Cursor-reactive glass profile card featuring quick actions (one-click email copy, GitHub link, and instant resume modal).
- **Pinned Case Studies** — Detailed engineering write-ups for **Save the Strays** and **TrackInn: Property Management System**, complete with interactive SVG system/schema previews and expandable architecture notes.
- **Live `@dsenting` GitHub Repository Sync** — Automatically fetches public repositories from the GitHub REST API with language filtering, search/sorting, 5-minute `localStorage` caching, auto-refresh on tab focus, and a baked-in offline/sandbox fallback snapshot.
- **Printable Resume Modal** — Clean, print-optimized resume view accessible from the hero, developer card, and background tabs (`Ctrl/Cmd + P` or built-in print button).
- **Slide-Over "Hire Me" Drawer** — Accessible inquiry drawer with form validation, quick-select project scope pills, and toast feedback alongside a dedicated contact section.

## Deploy

Because the entire site lives in `index.html`, no Node.js install or build step is needed.

### Deploy on Vercel (Recommended)

1. Go to [vercel.com/new](https://vercel.com/new) and sign in with GitHub.
2. Import **`dsenting/nebula-portfolio`**.
3. Keep the defaults (**Framework Preset:** `Other`, **Build Command:** empty, **Output Directory:** `.`).
4. Click **Deploy** — every push to `main` automatically redeploys.

### Deploy on GitHub Pages

1. Open **`dsenting/nebula-portfolio`** on GitHub and go to **Settings → Pages**.
2. Under **Build and deployment → Source**, select **Deploy from a branch**.
3. Choose branch **`main`** and folder **`/ (root)`**, then click **Save**.
4. Your site will be live at `https://dsenting.github.io/nebula-portfolio/` within a minute.

## Customization

### `PORTFOLIO_CONFIG`

Open `index.html` and locate `const PORTFOLIO_CONFIG` near the top of the `<script>` block:

```js
const PORTFOLIO_CONFIG = {
  // GitHub account(s) to fetch public repositories from
  githubUsers: ['dsenting'],
  // Exclude forked repositories from the live grid
  excludeForks: true,
  // Exclude archived repositories from the live grid
  excludeArchived: true,
  // Add repo names (e.g. 'temp-repo' or 'dsenting/temp-repo') to hide them
  hiddenRepos: ['nebula-portfolio'],
  // LocalStorage cache TTL (5 minutes)
  cacheTtlMs: 5 * 60 * 1000,
  // Background auto-refresh interval while tab is visible (5 minutes)
  autoRefreshMs: 5 * 60 * 1000,
  // LocalStorage key for cached repository payloads
  cacheKey: 'nebula_denniel_github_repos_v3'
};
```

- **Hide or show repositories:** Add or remove repository names (e.g., `'draft-repo'` or `'dsenting/draft-repo'`) in `hiddenRepos`. `nebula-portfolio` is hidden by default so the portfolio does not list itself.
- **Include forks or archived repos:** Flip `excludeForks` or `excludeArchived` to `false`.
- **Add a Live Demo button automatically:** On any public GitHub repository, click the gear icon next to **About** and set the **Website** URL (for example, your Vercel deployment URL). The portfolio reads each repo's `homepage` field from the GitHub API and automatically renders a **Live Demo** button on its card.

## Local Preview

Open `index.html` directly in your browser, or run any lightweight static server:

```bash
python3 -m http.server 8080
```

Then visit `http://localhost:8080`.
