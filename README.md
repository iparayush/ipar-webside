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

The repository includes:
- `main`: Next.js + Tailwind CSS + CodeMirror + MDX source + `.github/workflows/pages.yml`
- `gh-pages`: Pre-built static export (`out/` + `.nojekyll`) ready for branch-based GitHub Pages hosting
