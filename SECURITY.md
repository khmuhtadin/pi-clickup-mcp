# Security Policy

This pi extension performs OAuth against the official ClickUp MCP server and stores OAuth credentials locally.

## Credential storage

By default, credentials are stored at:

```text
~/.pi/agent/extensions/clickup-mcp/auth-store.json
```

This file is intentionally ignored by git and must not be committed.

## Reporting vulnerabilities

Please report security issues privately through GitHub Security Advisories if available, or by contacting the maintainer.

Do not open public issues that include access tokens, authorization codes, auth-store contents, npm tokens, or other secrets.
