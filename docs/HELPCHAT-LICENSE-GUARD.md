# HelpChat License Guard

This fork is maintained for HelpChat integration work.

## Allowed

- Chatwoot core files covered by the root `LICENSE` MIT Expat grant.
- Third-party dependencies only under their original compatible licenses, subject to separate dependency review before production use.

## Forbidden Without Separate Commercial Approval

- Anything under `enterprise/`.
- Any code covered by `enterprise/LICENSE`.
- Chatwoot Enterprise-only features, including production use of enterprise licensed modules.

## Operating Rule

Use the `helpchat-core-only` branch for HelpChat work. This branch removes the upstream `enterprise/` tree and includes a CI guard that fails if proprietary enterprise code is reintroduced during upstream sync.

If a future feature appears to require `enterprise/`, stop and obtain legal/commercial approval before implementation. Do not work around this by copying enterprise files into another path.

