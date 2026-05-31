# Provisionary Security Report

Generated: 2026-05-31T06:58:45.914Z

## Project Summary

- Files inspected: 7
- Detected services: 1
- API endpoints: 0
- Cloud resource usages: 0

## Required Secrets And Environment Variables

- No environment variable references detected.

## API Endpoint Summary

- No backend API endpoints detected.

## Security Controls

- Input Validation: not_applicable - Endpoint-level validation is inferred only when validation libraries or framework validators are detected.
- Authentication: not_applicable - Authentication middleware was not proven for all endpoints.
- Authorization: not_applicable - Role or policy checks require endpoint-level review unless explicitly detected.
- Role Checks: unknown - Role evidence is only marked when role, policy, or permission checks are near endpoint handlers.
- Secure Secret Handling: unknown - Sensitive configuration is expected through environment variables when detected.
- Hardcoded Secret Avoidance: implemented - No open hardcoded secret findings are recorded.
- Cors Restrictions: unknown - CORS configuration requires framework-specific policy inspection.
- Rate Limiting: unknown - Rate limiting is not proven unless middleware is detected.
- Secure Headers: unknown - Secure headers require runtime configuration validation.
- Csrf Protection: unknown - CSRF applicability depends on cookie/session use and frontend/backend architecture.
- Output Encoding: unknown - Output encoding requires template and rendering context review.
- Safe Database Access Patterns: not_applicable - Database client usage was detected; query construction must be reviewed.
- Sql Injection Protection: not_applicable - Parameterized query evidence is not globally proven.
- Nosql Injection Protection: not_applicable - NoSQL access patterns require query/filter review.
- File Upload Validation: not_applicable - File upload validation must verify type, size, storage path, and malware controls.
- Logging Redaction: unknown - Logging was detected; redaction is not proven by static inventory.
- Error Handling Without Stack Trace Leakage: unknown - Error handling posture requires route and runtime configuration review.
- Dependency Lockfile Presence: missing - No dependency lockfile was detected.
- Container Hardening: not_applicable - Container hardening requires Dockerfile user, base image, and capability review.
- Iac Security Posture: not_applicable - IaC posture requires dedicated scanner results such as KICS/Checkov.

## Production Readiness

- Preview allowed: true
- Export allowed: true
- Production deploy allowed: true
- Government review ready: true

### Reasons

- No release-blocking security gates were triggered by available evidence.

## What Must Be Fixed Before Production

- No blocking manifest risks were detected from available evidence.
