# Ranivye's Blog

A Hexo-powered blog published with GitHub Pages.

## Local development

```sh
npm ci
npm run server
```

Generate the production site with `npm run generate`. The generated files are
written to `public/`.

## Publishing

The repository must be named `blog` for its Pages URL to be
<https://ranivye.github.io/blog/>. GitHub Actions publishes on pushes to `main`
or when the **Deploy Hexo site to GitHub Pages** workflow is run manually.
Publishing is skipped until the repository has that name.

The Hexo `root` setting is `/blog/` so assets and links work from the project
site path.
