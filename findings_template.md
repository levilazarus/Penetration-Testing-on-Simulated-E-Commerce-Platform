# Findings Template

| ID | Vulnerability | Affected Component | Evidence | CVSS | Risk | Fix Summary |
|----|---------------|--------------------|---------|------|------|-------------|
| P-001 | SQL Injection | /api/login | Screenshot + payload | 8.8 | High | Use prepared statements; validate inputs |
| P-002 | XSS | /reviews | PoC `<script>` | 6.1 | Medium | Output encoding; CSP |

## Reproduction Steps (Example)
1. Navigate to `/api/login`
2. Submit payload `' OR 1=1--` in the username field
3. Observe bypassed authentication

## Remediation
- Parameterized queries
- Server-side validation
- Centralized input sanitization
