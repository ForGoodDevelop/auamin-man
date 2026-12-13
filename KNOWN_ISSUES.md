# Known issues and roadmap｜已知限制與路線圖

Public Edition v1.5.0 portfolio preview, 2026-12-13. The following issues were identified in the prior engineering work or specified for remediation. Public-edition fix status remains unverified.

| ID | Issue | Priority / acceptance |
| --- | --- | --- |
| DEFECT-01 | Health incident log can grow abnormally through state transitions | P0; verify lifecycle closure, throttling and storage management |
| DEFECT-06 | Background-tab wakeups and CDP attachment lifecycle may increase resource pressure | P0; verify passive discovery, bounded probing and resource release |
| DEFECT-05 | Temporary-to-permanent conversation ID transition may lose monitoring association | P1; verify safe rebinding and separation |
| DEFECT-10 | Newly hydrated Dot approval card may be incorrectly treated as historical | P1; verify state transition and historical-event protection |
| Session isolation | Overlapping sessions, duplicate tabs and attribution boundaries | P0 verification; ensure no cross-scope authorization |
| Onboarding | Generic local and Drive setup, Setup Assistant and Prompt Studio | Public target; completion not verified |
| Release readiness | Clean source, image resources, public package, native Windows acceptance | Pending |

## Roadmap
1. Independent public source snapshot and publication audit.
2. Core defect remediation and targeted regressions.
3. Generic onboarding and deterministic prompt generation.
4. Windows build, packaging, acceptance, checksums and release documentation.

All status changes require evidence. The v1.4.0 private build is not the v1.5.0 public installer.
