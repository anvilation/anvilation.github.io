# anvilation.github.io

Source for the Anvilation portfolio site, published with GitHub Pages at <https://anvilation.github.io/>.

Built with Vue 3, TypeScript, Vite, Tailwind CSS 4 and daisyUI.

## Setup

You need Node.js `^22.22.2`, `^24.15.0` or `>=26` (see `engines` in `package.json`).

```sh
git clone https://github.com/anvilation/anvilation.github.io.git
cd anvilation.github.io
git checkout development
npm install
```

## Development

| Command | What it does |
|---|---|
| `npm run dev` | Starts the dev server at <http://localhost:5173> with hot reload |
| `npm run build` | Type-checks and builds the production site into `dist/` |
| `npm run preview` | Serves the built `dist/` locally to check it before deploying |
| `npm run lint` | Runs ESLint and fixes what it can |
| `npm run format` | Formats `src/` with Prettier |

### Project layout

```
src/
  main.ts          App entry: router, icons, analytics
  App.vue          Page shell
  router/          Routes
  views/           Pages (Home, Not Found)
  components/      Header, footer and other components
  assets/          Logo and global CSS (Tailwind)
public/            Files copied as-is (favicon)
```

## Deploying

Work happens on `development`; the live site is built from `master`.

1. Commit and push your changes to `development`.
2. Open a pull request from `development` into `master` and merge it.
3. The **Deploy static content to Pages** workflow (`.github/workflows/deploy.yml`) runs on every push to `master`. It installs dependencies with `npm ci`, runs `npm run build`, and publishes `dist/` to GitHub Pages.

You can watch the deploy, or re-run it by hand, from the repository's **Actions** tab (the workflow also has a manual **Run workflow** button).

For the workflow to publish, the repository's **Settings → Pages → Build and deployment → Source** must be set to **GitHub Actions**.

## Analytics

The site uses a self-hosted [Umami](https://umami.is/) instance at `analytics.anvilation.com`. Its settings are in two places, which should be kept in step:

- the tracking `<script>` in `index.html`
- the `VueUmamiPlugin` config in `src/main.ts`, which also tracks route changes

## Dependency updates

Dependabot (`.github/dependabot.yml`) opens pull requests against `development`:

- **npm:** weekly. Minor and patch updates are grouped into one PR; each major upgrade gets its own PR.
- **GitHub Actions:** monthly, grouped into one PR.

Security updates are opened against `master`. Run `npm audit` locally to check for known vulnerabilities.
