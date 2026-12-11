# David Suárez Martel — Portfolio

Personal portfolio built with Astro and deployed on GitHub Pages.

## Local development
```bash
npm install
npm run dev
```

## Production build
```bash
npm run build
npm run preview
```

## GitHub Pages
In repository **Settings → Pages**, choose **GitHub Actions** as the deployment source. The workflow in `.github/workflows/deploy.yml` publishes the `dist/` folder on every push to `main`.

Edit `src/pages/index.astro` to update the biography, projects, technologies and contact information.
