# USTP CI/CD Tetris

A web-based Tetris game developed as part of the USTP CI/CD course.

## Live Application

🌐 GitHub Pages:

https://MCBurgerHD.github.io/ustp-cicd-ws2026/

## Workflow Status

### Build
![Build](https://github.com/MCBurgerHD/ustp-cicd-ws2026/actions/workflows/build.yml/badge.svg?event=push)

### Publish
![Publish](https://github.com/MCBurgerHD/ustp-cicd-ws2026/actions/workflows/publish.yml/badge.svg)

### Release
![Release](https://github.com/MCBurgerHD/ustp-cicd-ws2026/actions/workflows/release.yml/badge.svg)

## Requirements

- Node.js 20+
- npm 10+

Verify installation:

```bash
node --version
npm --version
```

## Install Dependencies

```bash
npm install
``bash
npm start
```

Open:

```text
http://localhost:3000
```

## Run Tests

```bash
npm test
```

## Create Production Build

```bash
npm run build
```

Build artifacts are generated in:

```text
dist/
```

## CI/CD Overview

### Build Workflow

Runs on:

- Pull Requests
- Pushes to main

Performs:

- Dependency installation
- Linting
- Unit tests
- Production build
- Artifact upload

### Publish Workflow

Can be triggered manually and:

- Downloads build artifacts
- Publishes the application to GitHub Pages

### Release Workflow

Runs when a version tag is pushed:

```text
vX.X.X
```

Creates a GitHub Release with:

- Generated release notes
- Build artifact attachment
