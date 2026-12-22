# Repository Guidelines

## Project Structure & Module Organization

ShopLedger is a small Node.js/Express application. `server.js` starts Express and mounts the routers in `routes/`. Business logic belongs in `lib/` (pricing, tax, inventory, orders, ledger, storage, and reports); shop settings and coupon/GST configuration are in `config.js`. The browser interface is `public/index.html`, `public/js/app.js`, and `public/css/style.css`. `data/db.json` is the local JSON database. Architecture notes are in `docs/`. No test directory or test files are currently present.

## Build, Test, and Development Commands

- `npm install` installs the dependencies declared in `package.json`.
- `npm start` runs `node server.js`; the default port is 3000 and can be changed with `PORT`.
- `npm test` currently exits with “no test specified”; do not treat it as a passing test suite.

There is no build, lint, or formatting script configured. After changes, manually check the affected route and UI behavior; add focused tests when introducing test infrastructure.

## Coding Style & Naming Conventions

Match the existing CommonJS JavaScript style: two-space indentation, single-quoted strings, semicolons, and `var`. Use lower camel case for functions and variables, and descriptive route paths such as `/orders/:id/cancel`. Keep HTTP request handling in `routes/` and reusable calculations or data operations in `lib/`. Avoid adding dependencies for small utilities.

## Testing Guidelines

No framework, coverage target, or test naming pattern is established. If adding tests, document the chosen command and use names that identify the behavior, such as `orders-cancel.test.js`. Cover validation failures and side effects on `data/db.json` as well as successful cases.

## Commits and Pull Requests

Git history is unavailable in this checkout, so there is no observed commit convention. Use a short imperative summary (for example, `Fix order stock validation`). A pull request should describe the behavior change, list manual or automated checks, link any related issue, and include screenshots for visible UI changes.

## Security and Data Handling

Do not commit real customer data or secrets. `data/db.json` contains customer and ledger records; use synthetic data for development. Treat `config.js` as configuration, not a secure secret store, and do not expose admin credentials in logs or URLs.
