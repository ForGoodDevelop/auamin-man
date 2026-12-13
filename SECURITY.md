# Security and authorization｜安全與授權

AuAmin Man is designed around explicit, limited and revocable user authorization. The baseline architecture documents conversation/profile boundaries, time limits, unique card attribution, risk review and an emergency stop. Public-edition acceptance of these controls remains pending.

The public repository is a documentation preview. No public executable is supplied. Do not treat this documentation as a security certification.

## Data handling principles
- Keep live credentials, tokens, browser profiles, private conversations and raw evidence out of public releases.
- Use synthetic or de-identified regression fixtures.
- Preserve historical evidence and restrict archive destinations to those intentionally configured by the user.
- Review unfamiliar or uncertain requests manually; a workflow companion must not expand authority beyond the user's actual grant.
- Use separate public/private installation and configuration.

## Reporting a security concern
Avoid posting credentials or personal evidence in public issues. Contact the repository maintainers using a mutually agreed private channel. A dedicated vulnerability reporting process has not yet been published.
