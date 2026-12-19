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

GitHub Actions publishes on pushes to `main` or when the **Deploy Hexo site to
GitHub Pages** workflow is run manually. The site is published at
<https://ranivye.github.io/sojizh/>.

The Hexo `root` setting is `/sojizh/` so assets and links work from the project
site path.
