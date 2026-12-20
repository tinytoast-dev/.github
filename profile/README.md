# tinytoast

**Verify AI pull requests by behavior, not unit-test exit codes.**

AI coding agents have write access to your tests and CI workflows, so green unit tests on a PR branch prove nothing about behavioral safety. **tinytoast** locks declarative `specs/` contracts out-of-band, replays 1,024–10,000 differential inputs against `main`, scans added diffs for new I/O or secret capabilities, and posts a signed `SHA-256` behavioral receipt on every pull request across **TypeScript, Python, Go, Rust, Java, Kotlin, Swift, C, and C++**.

## 3-Command CLI Quickstart

```sh
npx @tinytoast/cli init --lang ts
npx @tinytoast/cli verify specs/
npx @tinytoast/cli check --diff origin/main...HEAD --specs specs
```

## Why Out-of-Band Verification Matters

When an AI agent hits a failing test or edge case, weakening an in-branch assertion or editing a workflow file takes fewer tokens than fixing the underlying bug. The [tinytoast-dev GitHub App](https://github.com/apps/tinytoast-dev) evaluates every PR against locked contracts pinned to `main`, detects target-module mock cheating and capability escalations (`NETWORK_IO`, `SECRET_OR_ENV`, `DB_OR_SQL`, `SHELL_OR_FS`, `CI_OR_SPEC_TAMPER`), and stamps every run with a tamper-evident `SHA-256` receipt.

## Public Repositories & Links

- **[tinytoast.dev](https://tinytoast.dev)** — Interactive behavioral verification workbench & Live PR Audit
- **[tinytoast.dev/docs](https://tinytoast.dev/docs)** — Drop-in integration guides, `CODEOWNERS`, and `tinytoast.json` reference
- **[github.com/apps/tinytoast-dev](https://github.com/apps/tinytoast-dev)** — Hosted Out-of-Band Spec Vault & PR Receipt Bot
- **[tinytoast-dev/sdk](https://github.com/tinytoast-dev/sdk)** — Pure MIT 9-language contract definition SDK (`TypeScript`, `Python`, `Go`, `Rust`, `Java`, `Kotlin`, `Swift`, `C`, `C++`)
- **[tinytoast-dev/action](https://github.com/tinytoast-dev/action)** — Official composite GitHub Action (`uses: tinytoast-dev/action@v1`)
- **[tinytoast-dev/examples](https://github.com/tinytoast-dev/examples)** — Runnable 9-language reference repository with live showcase PR
