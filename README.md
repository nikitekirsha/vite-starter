# vite-starter

starter template for static markup built with vite, vituum, twig, scss, typescript

## setup

```bash
pnpm install
```

## scripts

```bash
pnpm dev         # dev server
pnpm build       # build to dist
pnpm preview     # preview the built dist
pnpm lint        # eslint + stylelint
```

## structure

```
src/
  pages/               twig pages
  layouts/             base templates
  components/          twig components
  styles/              scss, entry point main.scss
  scripts/             typescript, entry point main.ts
public/
  images/              static assets, sprite.svg
vite-plugins/
  asset-manifest.js    generates js/assets-manifest.json on build
```

## build

js and css filenames contain a hash, the asset manifest with paths is at `dist/js/assets-manifest.json`
