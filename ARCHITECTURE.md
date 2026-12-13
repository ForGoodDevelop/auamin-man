# Architecture｜系統工程架構

Public Edition v1.5.0 target design, derived from the documented v1.4.0 baseline. This is an architecture overview, not an assertion that the public implementation has passed acceptance.

```mermaid
flowchart TD
    H[Human / explicit authorization] --> UI[Local dashboard]
    UI --> E[Deterministic workflow and session engine]
    B[Chrome / Edge] --> A[Browser adapter and mode classifier]
    A --> E
    E --> P[Authorization and event attribution]
    P --> R[Risk review / emergency stop]
    P --> S[Evidence and local persistence]
    S --> D[Optional Google Drive archive]
    W[Independent health watchdog] --> UI
    C[Diagnostic CLI] --> S
    T[Planned template-based Prompt Studio] --> UI
```

## Baseline design
- Go core, documented zero external Go module dependencies and Zero-LLM runtime.
- Loopback dashboard with token authentication and serialized state refresh.
- Browser adapter distinguishes Chat, Work, Dot and Unknown using deterministic signals.
- Session scopes include a specific conversation and a verified browser profile; event identity and lifecycle records support attribution and deduplication.
- Relative active-time and absolute deadline timers; session state transitions, risk notifications and emergency stop.
- Local persistence and evidence archiving with SQLite; optional authorized Drive synchronization.
- Independent health watchdog, diagnostic CLI and local notifications.

## Public edition changes
- Separate install/data locations, program identity, ports, configuration and local credentials.
- Generic archive destination and local-only mode; optional Drive setup with OAuth.
- Static public artwork; original dynamic companion engine excluded from public packaging.
- Planned deterministic bilingual Setup Assistant and Prompt Studio.
- Resource and lifecycle fixes, safe session isolation and synthetic regression cases.

## Engineering boundaries
User authorization is scope-limited and revocable; uncertain states call for review, not implicit authorization. The design does not rely on language-model interpretation of approval cards. Evidence and personal configuration must remain separate from public example datasets. Historical evidence is preserved rather than overwritten.

See [security](SECURITY.md) and [known issues](KNOWN_ISSUES.md).

## 中文摘要
本架構沿用既有 Go、DOM 模式辨識、工作階段、事件歸屬、SQLite、本機／雲端採證及 Watchdog 的分層設計。公開版需完成獨立安裝與資料隔離、泛用設定、重大缺陷修正與靜態美術替換。架構圖為設計摘要，不是公開版實測截圖。
