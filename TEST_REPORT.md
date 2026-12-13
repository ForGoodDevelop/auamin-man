# Test evidence｜測試報告

## Evidence status (2026-12-13)

| Evidence tier | v1.4.0 historical delivery report | Public Edition v1.5.0 |
| --- | --- | --- |
| Go regression | Reported PASS, 186.602 s, zero failures | Not independently rerun |
| Linux + headless Chrome | Reported PASS | Pending |
| Windows x64 cross-compilation / PE resources | Reported PASS for historical binaries | Pending clean public build |
| Native Windows UAT | Partial subsequent observations; not fully accepted | Pending |
| Real OAuth / Drive setup | Historical test coverage reported; public setup not verified | Pending |
| Public-source and package audit | Not applicable to private baseline | Pending |

Source: v1.4.0 engineering delivery TEST_REPORT.md and v1.5.0 public specification. Figures are transcribed as historical reported results, not independently reproduced by the portfolio author. Raw private logs and samples are not published.

## Historical coverage

- Mode classification, delayed/unknown UI handling, historical-card protection.
- Browser profile isolation, event attribution, overlapping sessions and deduplication.
- SQLite migration and historical evidence preservation.
- UI state refresh, notification flows, emergency stop.
- Local and Drive archive behavior and OAuth PKCE test coverage.
- Historical 1/10/100/500-tab benchmark cases.

The baseline's dynamic mascot tests do not establish public-edition behavior. Later native observations identified resource and lifecycle issues; see [KNOWN_ISSUES](KNOWN_ISSUES.md).

## Public release acceptance
Record actual commands, exit codes, environment, build identifiers, test logs, synthetic cases, native Windows checks, and artifact hashes before marking a public release passed. Cross-compilation is not a native Windows acceptance test.

目前尚無本公開版可重現的測試輸出及正式公開安裝包；不得將歷史基線 PASS 當作 v1.5.0 PASS。
