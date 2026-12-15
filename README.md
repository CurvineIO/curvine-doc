# Curvine Documents

[![FOSSA Status](https://app.fossa.com/api/projects/git%2Bgithub.com%2FCurvineIO%2Fcurvine-doc.svg?type=shield)](https://app.fossa.com/projects/git%2Bgithub.com%2FCurvineIO%2Fcurvine-doc?ref=badge_shield)

The documentation site is built with Fumadocs in [`site/`](site/). The repository-root `docs/`, `blog/`, `i18n/`, and `static/` directories are content sources; the old root-level Docusaurus application is no longer used.

## Develop

Use Node.js 22:

```bash
cd site
npm ci
npm run dev  # http://localhost:3000
```

To check the site locally, run `npm run sync`, `npm run typecheck`, and `npm run build` in `site/`. See [site/README.md](site/README.md) for details. Changes merged to `main` are deployed by `.github/workflows/deploy-fumadocs.yml`.

## License

[![FOSSA Status](https://app.fossa.com/api/projects/git%2Bgithub.com%2FCurvineIO%2Fcurvine-doc.svg?type=large)](https://app.fossa.com/projects/git%2Bgithub.com%2FCurvineIO%2Fcurvine-doc?ref=badge_large)
