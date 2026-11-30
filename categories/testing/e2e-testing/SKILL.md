---
name: e2e-testing
version: "2026.11.30-1"
synced-at: "2026-11-30T08:41:13"
description: "Playwright E2E testing patterns, Page Object Model, configuration, CI/CD integration, artifact management, and flaky test strategies. Scope: Playwright/browser web projects only — NOT for WeChat miniprogram suites (miniprogram-automator) or other non-Playwright harnesses."
metadata:
  origin: ECC
---

# E2E Testing Patterns

Comprehensive Playwright patterns for building stable, fast, and maintainable E2E test suites.

## Test File Organization

```
tests/
├── e2e/
│   ├── auth/
│   │   ├── login.spec.ts
│   │   ├── logout.spec.ts
│   │   └── register.spec.ts
│   ├── features/
│   │   ├── browse.spec.ts
│   │   ├── search.spec.ts
│   │   └── create.spec.ts
│   └── api/
│       └── endpoints.spec.ts
├── fixtures/
│   ├── auth.ts
│   └── data.ts
└── playwright.config.ts
```

## Core Rules

- **Use Page Object Model (POM):** Encapsulate `data-testid` locators and page actions in page classes; wait on `waitForResponse` / `networkidle` rather than arbitrary timeouts.
- **Prevent flakiness:** Use auto-wait locators (`page.locator(...).click()`), wait for specific responses instead of `waitForTimeout`, and quarantine flaky tests with `test.fixme` / `test.skip`.
- **Debug flakiness:** Run `npx playwright test <spec> --repeat-each=10` or `--retries=3`.
- **Capture artifacts on failure:** Configure `trace: 'on-first-retry'`, `screenshot: 'only-on-failure'`, and `video: 'retain-on-failure'`.
- **Guard critical flows:** Skip real-money / production-mutating flows when `NODE_ENV === 'production'`.

## References

| Topic | Contents | Guide |
|-------|----------|-------|
| **POM & Configuration** | `ItemsPage` POM example, `test.describe` structure, `playwright.config.ts` | [pom-and-config.md](references/pom-and-config.md) |
| **Flaky Tests, Artifacts & CI** | Quarantine, race/network/animation fixes, screenshots/traces/video, GitHub Actions, report template, Web3 & financial flows | [flaky-artifacts-ci.md](references/flaky-artifacts-ci.md) |
