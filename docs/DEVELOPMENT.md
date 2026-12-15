# Development Guide

This document describes the development workflow for contributors.

## Branch Protection

The `main` branch is protected. All changes must go through pull requests.

## Development Process

1. **Create a feature branch**
   ```bash
   git checkout -b feature/your-feature-name
   ```

2. **Make changes and test**
   ```bash
   go test ./...
   go build
   ```

3. **Lint your code**
   ```bash
   golangci-lint run
   ```

4. **Commit with descriptive messages**
   ```bash
   git add .
   git commit -m "Add: descriptive message about your changes"
   ```

5. **Push and create PR**
   ```bash
   git push -u origin feature/your-feature-name
   gh pr create --title "Your PR title" --body "Description of changes"
   ```

6. **Wait for CI checks** - GitHub Actions will run linting and tests

7. **Merge after approval** - Once CI passes and PR is approved

## CI and automation

All workflows live in `.github/workflows/`.

| Workflow | Trigger | Purpose |
|----------|---------|---------|
| `ci.yml` (CI) | Pushes and pull requests to `main` | `go test -race` with coverage (uploaded to Codecov), `golangci-lint`, build |
| `security-scan.yml` (Security Scanner) | Pushes and pull requests to `main`, weekly, manual | gosec (SARIF to code scanning), govulncheck, gitleaks |
| `release.yml` (Release) | Tags matching `v*` | GoReleaser: binaries, GitHub Release, Homebrew tap formula |
| `telegram-bot.yml` | Hourly, manual | Check for new events and send Telegram notifications |
| `telegram-bot-commands.yml` | Every 6 hours, manual | Restart the long-polling Telegram command processor |
| `telegram-daily-digest.yml` | Daily 09:00 UTC, manual | Send daily digests from queued events (`vga-events-bot`) |
| `telegram-weekly-digest.yml` | Mondays 09:00 UTC, manual | Send weekly digests from queued events (`vga-events-bot`) |
| `telegram-digest.yml` | Daily and Mondays 09:00 UTC, manual | Digest delivery via `vga-events-telegram` |
| `telegram-reminders.yml` | Daily 09:00 UTC, manual | Send event reminders |
| `telegram-weekly-stats.yml` | Sundays 23:59 UTC, manual | Archive the weekly statistics |
| `health-check.yml` | Daily 10:00 UTC, manual | Fail if critical Telegram workflows are stale or failing: `telegram-bot.yml` after 24 hours (scheduled hourly, but GitHub cron delays have left gaps of more than 8 hours between successful runs), `telegram-bot-commands.yml` after 24 hours (scheduled every 6 hours, but GitHub cron delays have left gaps of more than 12 hours between successful runs), `telegram-daily-digest.yml` after 32 hours (daily) |
| `keep-alive.yml` | 1st and 15th of each month, manual | Re-enable scheduled workflows so GitHub does not disable them for inactivity |

Dependency updates come from Dependabot (`.github/dependabot.yml`): Go modules (minor and patch updates grouped) and GitHub Actions, weekly. Dependabot pull requests run the full CI and security scan like any other pull request.

Workflows must not commit generated reports. Scan and coverage output (`report.md`, `vuln-check.txt`, `*.sarif`, `coverage.out`, and so on) is ignored via `.gitignore`; publish it as a workflow artifact or job summary instead.

## Testing

- Add tests for new features in `*_test.go` files
- Use `testdata/fixtures/` for test HTML fixtures
- Run tests: `go test -v ./...`
- Check coverage: `go test -cover ./...`
- **Test coverage:** measured in CI and uploaded to Codecov; avoid hard-coding a percentage because it changes with every revision
  - internal/calendar: 98.8%
  - internal/course: 96.0%
  - internal/event: 89.0%
  - internal/logger: 89.2%
  - internal/crypto: 86.4%
  - internal/filter: 85.6%
  - internal/scraper: 85.6%

## Code Style

- Follow standard Go conventions
- Use `gofmt` (automatic with most editors)
- Keep functions focused and testable
- Add comments for exported functions

## Quick Debug Commands

- Use `--verbose` flag to see debug output
- Check `~/.local/share/vga-events/` for snapshot files
- Use `--refresh` to reset state for testing

See [DEBUGGING.md](DEBUGGING.md) for detailed debugging techniques.

## Gist persistence

GitHub does not support conditional `PATCH` requests on Gists. Before saving a
loaded revision, the storage checks its ETag using a conditional GET with
`If-None-Match`. Only `304 Not Modified` permits the write; changed state or a
failed revision check aborts the save. This is best-effort stale-state detection,
not atomic compare-and-swap: a concurrent writer can still race between GET and
PATCH. Callers must reload and reapply their mutation after `ErrGistConflict`.

Reference: [GitHub REST API conditional requests](https://docs.github.com/en/rest/using-the-rest-api/best-practices-for-using-the-rest-api#use-conditional-requests-if-appropriate).
