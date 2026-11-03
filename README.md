# Samochody

Public GitHub Pages host for the private [Driver](https://github.com/tzunamipl/Driver) game.
The `Deploy GitHub Pages` workflow checks out Driver, builds it with Vite and
publishes it to https://tzunamipl.github.io/Samochody/.

## Setup

Settings > Pages > Source: **GitHub Actions**.

Settings > Secrets and variables > Actions:

| Kind     | Name                | Value                                                                 |
|----------|---------------------|-----------------------------------------------------------------------|
| Secret   | `DRIVER_REPO_TOKEN` | Fine-grained PAT, repo `tzunamipl/Driver`, Contents: Read-only        |
| Variable | `GA_MEASUREMENT_ID` | `G-QKTYH8D4RV` (Google Analytics; loaded only after player consent) |
| Variable | `LEADERBOARD_URL`   | Leaderboard worker URL (optional; unset = no online times/editor saves) |

Deploys run on push here, manually from the Actions tab, or when Driver sends a
`driver-updated` repository dispatch.

## License

Proprietary, all rights reserved. See [LICENSE](LICENSE).
