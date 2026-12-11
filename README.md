# IELTS Learning App

Project source repository for the IELTS learning application.

## Run locally

1. Install Node.js (use the version supported by the project dependencies).
2. Install dependencies with `npm ci`.
3. Start the development server with `npm run dev`.
4. Open the local URL printed by Vite (the project defaults to port `8080`).

## Checks

- `npm run typecheck`
- `npm test`
- `npm run build`

## Releases

After the complete project source has been uploaded to the `main` branch, push a version tag such as `v1.0.0`. The GitHub Actions release workflow will run the project checks and create a GitHub Release with GitHub's downloadable source archives.

This repository currently contains the release setup only; the application source still needs to be uploaded from the supplied ZIP before a working app release can be built.
