# New Utility Design Committee

Static website for [newutilitydesign.com](https://newutilitydesign.com), built with [Astro](https://astro.build) and deployed on [Netlify](https://www.netlify.com).

## Setup

```sh
npm install
npm run dev       # dev server at localhost:4321
npm run build     # production build to ./dist/
npm run preview   # preview the build locally
```

## Images

Project photos go in `public/images/`. The homepage expects these files:

- `UtilityBench.webp`
- `console-table.webp`
- `monolith-dining-set.webp`
- `vacanseat.webp`

## Deployment

Push to GitHub and connect the repo in the Netlify dashboard. Build settings are configured in `netlify.toml`.
