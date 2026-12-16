# kafiq design notes

These design notes explain why kafiq keeps its auth scheme report sorted, small and free of runtime dependencies.

Scope: auth scheme for HTTP exchanges, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Redirects drop or keep the method depending on the status code, so the parser treats that case explicitly.
