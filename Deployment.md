# Deployment

The application is deployed on **GitHub Pages** using **GitHub Actions**.

## Deployment URL

```txt
https://factoriaf5-asturias.github.io/project-p5-digital-academy-team2-the-univers-of-things/
```

## Git Flow for Deployment

The team worked with forks and branches during development.

The deployment workflow runs when changes are pushed to the `main` branch of the main repository. This means that features must be reviewed and merged into `main` before being deployed.

## Vite Configuration

Because the project is deployed in a GitHub Pages repository path, Vite needs a custom `base` value:

```js
base: '/project-p5-digital-academy-team2-the-univers-of-things/'
```

This ensures that assets load correctly after deployment.

## GitHub Actions Workflow

The deployment is automated with the workflow located in:

```txt
.github/workflows/deploy.yml
```

The workflow:

- Runs on push to `main`
- Installs dependencies with `npm ci`
- Builds the app with `npm run build`
- Uploads the `dist` folder
- Deploys the build to GitHub Pages

## Build Output

The production build is generated in:

```txt
dist/
```

This folder is the version published by GitHub Pages.

## Routing

The project uses hash-based routing with Vue Router, which helps avoid page refresh errors on GitHub Pages.