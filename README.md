# SentinelQA

An automated End-to-End (E2E) UI and API contract testing framework built with TypeScript, Playwright, and Zod. Built to validate critical user workflows, enforce strict API response schemas, and simulate network failures in CI/CD pipelines.

## Key Capabilities
- **Page Object Model (POM):** Clean separation between UI locators, reusable page actions, and test assertions for maintainable test suites.
- **API Contract Validation:** Combines Playwright's `APIRequestContext` with `Zod` schemas to catch unexpected payload changes and type regressions.
- **Network Fault & Latency Injection:** Intercepts browser traffic to verify graceful UI error handling under `500` server errors, timeouts, and expired sessions.
- **Authenticated State Reuse:** Authenticates once per worker and caches storage state across test files to cut suite execution time.
- **CI/CD Reporting:** Runs headless across Chromium and Firefox in GitHub Actions, uploading interactive HTML reports, screenshots, and execution traces on failure.

## Setup & Execution

### Install Dependencies & Browsers
```bash
git clone https://github.com
cd sentinelqa
npm install
npx playwright install --with-deps
```

### Run Test Suites
```bash
# Run all tests headless
npm test

# Run only API contract checks
npm run test:api

# Run E2E tests in interactive UI mode
npx playwright test --ui

# View last HTML report
npx playwright show-report
```

## Environment Variables
Create a `.env` file based on `.env.example`:
```env
BASE_URL=https://vercel.app
TEST_USER_EMAIL=qa@example.com
TEST_USER_PASSWORD=your_test_password
```

## License
MIT
