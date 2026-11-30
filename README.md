# Vector Blocks

A polished, browser-playable Tetris game built with TypeScript. Stack pieces, clear lines, and see how long you can keep the board alive.

## Run locally

```sh
npm install
npm run dev
```

Vite prints a local URL where you can play. To create and preview a production build:

```sh
npm run build
npm run preview
```

## How to play

| Action | Keys |
| --- | --- |
| Move | ← / → (or A / D) |
| Soft drop | ↓ (or S) |
| Rotate | ↑ / X (or W) |
| Hard drop | Space |
| Hold piece | C (or Shift) |
| Pause / resume | P (or Escape) |
| Restart after game over | Enter |

On small screens, use the touch controls below the board. The game includes a seven-piece randomizer, a ghost piece, a hold slot, a five-piece preview, level progression, and a locally saved high score.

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
