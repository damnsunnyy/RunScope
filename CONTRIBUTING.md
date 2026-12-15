# Contributing to RunScope

## Local checks

Run the built-in Node.js test suite, syntax checks, and production build:

```bash
npm test
npm run check
npm run build
```

No package installation is required. Keep the application dependency-free unless a new dependency has a clear security and maintenance benefit.

## Engineering expectations

- Keep metric calculations in `src/metrics.mjs` as pure functions.
- Use UTC consistently for daily aggregation.
- Handle incomplete or malformed GitHub API responses without crashing the dashboard.
- Escape API-derived text before rendering HTML and validate external links.
- Add tests for metric edge cases and document any change in metric definitions.

## Pull requests

Include the affected metric, expected behaviour, tests run, and a short note on API/rate-limit implications.
