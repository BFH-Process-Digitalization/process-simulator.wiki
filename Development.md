Requires Node 22.

```bash
npm install
npm run dev          # http://localhost:5173
npm test             # unit and engine verification tests (vitest)
npm run lint         # eslint
npm run typecheck    # tsc -b
npm run build        # the web app into dist/
```

`npm run build:cli` bundles the engine as `dist-cli/procsim.mjs` (see [Command line](Command-line)); `npm run procsim` runs it.

`npm run build:plugin` builds the Camunda Modeler plugin into `camunda-plugin/dist/process-simulator`. It reuses the engine and the panels of the web app.

`npm run notices` regenerates `THIRD_PARTY_NOTICES.md` from the dependency tree; run it after changing dependencies.

The simulation engine is in `src/sim`. It is a seeded discrete-event simulation that runs in a Web Worker, so the page stays responsive during long runs.

Every push to `main` builds and publishes the app to GitHub Pages (`.github/workflows/pages.yml`). It is a static site; everything runs in the browser.
