# Security Policy

## Scope

Cratelo processes image files locally using bundled decoder libraries. The main security
surface is **malformed image input** — a crafted HEIC/HEIF or other image file could
target parser vulnerabilities.

## Reporting a vulnerability

Please do **not** open a public GitHub issue for security matters.

Email: **[yinchine@getlifescheduler.com](mailto:yinchine@getlifescheduler.com)**
Subject line: `Cratelo Security Report`

Include:

- Affected version (see About page or msix package version)
- Steps to reproduce / sample file
- Impact assessment if known

## Response

- Acknowledgement within 72 hours
- Fix prioritized based on severity
- Credit in release notes if you want it (your choice)

## Supported versions

Only the latest released version receives security fixes.

## Note on file handling

Cratelo never transmits files. Any security impact is local to the user's machine and
cannot be triggered remotely by us or by third parties through our infrastructure.
