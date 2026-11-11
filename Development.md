Requires Node 22.

```bash
npm install
npm run dev        # http://localhost:5173
npm test
npm run lint && npm run typecheck && npm run build
```

`npm run build:plugin` builds the Camunda Modeler plugin into `camunda-plugin/dist/process-simulator`. It reuses the engine and the panels of the web app.

The simulation engine is in `src/sim`. It is a seeded discrete-event simulation that runs in a Web Worker, so the page stays responsive during long runs.

Every push to `main` builds and publishes the app to GitHub Pages (`.github/workflows/pages.yml`). It is a static site; everything runs in the browser.
