# Google Drive and OAuth｜雲端歸檔設定

This is a planned public-edition onboarding guide, pending end-to-end validation.

The baseline design uses Desktop OAuth client configuration, PKCE, token refresh, destination preview/validation and an optional synchronization queue. No developer-owned folder ID or credential belongs in the public release.

## Expected workflow
- Select local-only mode if cloud archiving is not needed.
- For cloud archiving, configure an appropriate Google Cloud project and desktop OAuth client under the user's own account, with the required Drive API and consent settings.
- Review requested permissions and authorize intentionally.
- Select an existing authorized folder or create the suggested logical folder hierarchy: My Drive / AuAminMan / HITL_Archives.
- Validate the selected destination and verify a harmless test archive by reading it back.
- On failure, retain local records and show the pending synchronization state. Do not silently choose another folder.

Exact scopes, client settings and UI instructions will be confirmed against the public implementation. Never include live OAuth secrets, tokens, private folder IDs or account details in public screenshots or diagnostic examples.

中文：使用者可選擇純本機歸檔，或以自己的 Google Cloud 專案及 OAuth 授權設定 Drive 目的地。以上為設計流程，尚未完成公開版實機驗證。
