# Jade Guisiano Website - Editing and Recovery Guide

This folder contains the complete source needed to edit and republish Jade Eva
Guisiano's academic website.

## Website and repository

- Public website: https://jadeguisiano.com/
- GitHub repository: https://github.com/JadeGuisiano/JadeGuisiano.github.io
- Framework: Hugo Blox / Hugo
- Hosting: GitHub Pages
- Main branch: `main`

The custom domain and HTTPS are configured outside this archive through GitHub
Pages and the domain registrar. The source code itself is fully included here.

## Main files to edit

- Homepage and biography: `content/_index.md`
- Research: `content/research/index.md` (not published; kept as an archive)
- Publications: `content/publications/_index.md`
- Projects: `content/projects/_index.md` (not published)
- Talks: `content/talks/index.md`
- Teaching: `content/teaching/index.md`
- Contact: `content/contact/index.md`
- Profile and social links: `data/authors/me.yaml`
- Navigation menu: `config/_default/menus.yaml`
- Site settings and domain: `config/_default/hugo.yaml`
- Custom design and CSS: `layouts/_partials/hooks/head-end/jade-custom.html`
- Portrait and project images: `static/images/`
- Downloadable CV: `static/uploads/Jade_Guisiano_CV.pdf`
- Favicons: `assets/media/icon.svg` and `assets/media/icon.png`

## Install the tools

Install Git, Hugo Extended, Node.js and pnpm. The site was last verified with:

- Hugo Extended 0.161.1
- Node.js 24
- pnpm 11

Then open a terminal in this folder and install the JavaScript dependencies:

```bash
pnpm install
```

Hugo downloads its modules automatically during the first build. An internet
connection is therefore required the first time.

## Preview the site locally

```bash
pnpm run dev
```

Open `http://localhost:1313/`. Hugo refreshes the preview after saved changes.
Stop the server with `Ctrl+C`.

If port 1313 is occupied:

```bash
hugo server --disableFastRender --port 1314
```

## Check a production build

```bash
pnpm run build
```

The generated website is written to `public/`. That directory is temporary and
does not need to be backed up because Hugo recreates it from the source files.

## Publish changes

After checking the local preview:

```bash
git add .
git commit -m "Describe the website update"
git push origin main
```

The workflow in `.github/workflows/deploy.yml` automatically builds and deploys
the site to GitHub Pages. Deployment progress is visible in the repository's
Actions tab.

## Restore from this ZIP without Git history

If the repository is unavailable, extract the archive, create a new Git
repository, and connect it to a replacement remote:

```bash
git init
git add .
git commit -m "Restore complete website source"
git branch -M main
git remote add origin YOUR_REPOSITORY_URL
git push -u origin main
```

Do not commit passwords, registrar credentials, API keys, or other secrets.
None are required to edit or build the website and none are included here.

## What the backup intentionally excludes

- `.git/`: local Git history and metadata; the history remains on GitHub.
- `node_modules/`: regenerated with `pnpm install`.
- `public/`: regenerated with `pnpm run build`.
- `resources/`, caches and lock files created by the local Hugo server.
- macOS `.DS_Store` files.

All authored content, configuration, images, the downloadable CV, deployment
workflows, dependency manifests and design customizations are included.
