
This page explains how to run **The Univers of Things** locally.

## Local Requirements

To run the project locally, the following tools are needed:

- **Git**
- **npm**
- **Node.js** 

The project configuration specifies:

```txt
Node.js ^20.19.0 or >=22.12.0
```

## Clone the Repository

Each team member cloned their own fork of the original repository. This keeps each personal fork connected to the main team repository.

```bash
git clone https://github.com/YOUR-USERNAME/project-p5-digital-academy-team2-the-univers-of-things.git

```

## Install Dependencies

```bash
npm install
```

This installs the dependencies listed in `package.json` and `package-lock.json`.

## Run the Project Locally

```bash
npm run dev
```

The development server is configured with Vite to use port `5173`.

Local URL:

```txt
http://localhost:5173/project-p5-digital-academy-team2-the-univers-of-things/
```

## Available Local Commands

| Command | Description |
| --- | --- |
| `npm run dev` | Starts the local development server |
| `npm run build` | Creates the production build |
| `npm run preview` | Previews the production build locally |
