# AI Software Engineer Assignment (JS/TS)

This assignment evaluates your ability to:

- Set up a small JavaScript/TypeScript project to run reliably (locally + in Docker)
- Pin dependencies for reproducible installs
- Write focused tests to reproduce a bug
- Implement a minimal, reviewable fix

## Running Tests Locally

Make sure you have Node.js installed, then run:

```bash
npm install
npm test
```

## Running Tests with Docker

Make sure you have Docker installed, then run:

```bash
docker build -t assignment .
docker run assignment
```

## What Was Done

### 1. Dockerfile
A Dockerfile was created to run the test suite in a clean, non-interactive CI-style environment. It installs dependencies via `npm install` and runs tests by default using `CMD ["npm", "test"]`.

### 2. Pinned Dependencies
All dependency versions in `package.json` are pinned to exact x.y.z versions (no ^ or ~). No lockfiles are committed.

### 3. Bug Fix
A bug was identified in `src/httpClient.ts` where the OAuth2 token refresh logic failed to handle the case where `oauth2Token` was set to a plain object (not an instance of `OAuth2Token`). The fix adds an explicit `instanceof` check so any non-null, non-`OAuth2Token` value triggers a refresh.

Tests were written to reproduce the bug (failing before the fix) and verify the fix is correct.

See `EXPLANATION.md` for full details.

## Project Structure

```text
.
├── src/
│   ├── httpClient.ts
│   └── tokens.ts
├── tests/
│   └── httpClient.test.ts
├── Dockerfile
├── EXPLANATION.md
├── package.json
├── .gitignore
└── README.md
```
