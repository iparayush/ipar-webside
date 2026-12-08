# IPAR Programming Language Website

Official website for the **IPAR Programming Language** (`v0.1.0-alpha`) — *From Beginner to Native Machine Code*.

- Compiler repository: https://github.com/iparayush/IPAR
- GitHub Pages URL: https://iparayush.github.io/ipar-webside/

## Local Development

```bash
npm install
npm run dev
```

## Static Export (GitHub Pages)

```bash
GITHUB_PAGES=true npm run build
```

## Cloudflare Workers / Pages Deployment

This app uses Next.js static export (`output: "export"` -> `./out`). Do **not** use `npx opennextjs-cloudflare build`.

- **Cloudflare Workers Builds** (uses `wrangler.jsonc`):
  - **Build command:** `npm run build`
  - **Deploy command:** `npx wrangler deploy`
- **Cloudflare Pages**:
  - **Build command:** `npm run build`
  - **Build output directory:** `out`

The repository includes:
- `main`: Next.js + Tailwind CSS + CodeMirror + MDX source + `.github/workflows/pages.yml`
- `gh-pages`: Pre-built static export (`out/` + `.nojekyll`) ready for branch-based GitHub Pages hosting
