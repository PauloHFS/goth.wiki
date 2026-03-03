# Security Policy

## Supported Versions

| Version | Supported          |
| ------- | ------------------ |
| latest  | Yes                |
| < latest| No                 |

## Reporting a Vulnerability

We take the security of GOTH seriously. If you believe you have found a security vulnerability, please follow these steps:

1. **DO NOT** disclose the vulnerability publicly
2. Send a detailed report to: [your-email@example.com]
3. Include steps to reproduce the issue
4. We will respond within 48 hours

## Security Features

### Implemented Security Controls

#### 1. Request Body Size Limits
All form handlers use `http.MaxBytesReader` with 1MB limit to prevent memory exhaustion attacks.

```go
// Example: Limit request body size
r.Body = http.MaxBytesReader(w, r.Body, 1<<20) // 1 MB
```

**Affected endpoints:**
- `/register`
- `/login`
- `/forgot-password`
- `/reset-password`
- `/checkout/subscribe`
- `/profile` (POST)

#### 2. Path Traversal Prevention
File operations validate paths to prevent directory traversal attacks.

```go
// Example: Prevent path traversal
cleanPath := filepath.Clean(userPath)
if !filepath.IsLocal(cleanPath) {
    return fmt.Errorf("invalid path")
}
```

**Protected operations:**
- Avatar file uploads
- Configuration file loading
- Log level file operations

#### 3. Secure File Permissions
Files and directories use restrictive permissions:

| Type | Permission | Description |
|------|------------|-------------|
| Files | `0600` | Owner read/write only |
| Directories | `0750` | Owner rwx, group rx |

**Applied to:**
- Avatar files (`storage/avatars/*`)
- Storage directories
- Log level configuration files

#### 4. Input Validation
All user inputs are validated:

- File extensions (avatars: `.jpg`, `.jpeg`, `.png`, `.gif`)
- File sizes (max 2MB for avatars)
- Form data (sanitized and validated)

#### 5. Security Headers
HTTP security headers are configured:

- Content-Security-Policy (CSP)
- X-Content-Type-Options
- X-Frame-Options
- X-XSS-Protection
- Strict-Transport-Security

#### 6. Authentication & Authorization
- OAuth2 (Google, GitHub)
- 2FA/TOTP support
- RBAC with Casbin
- Session timeout (inactivity)
- CSRF protection

### Security Scanning

#### Automated Scans

We use `gosec` for automated security scanning:

```bash
# Run security scan
make sec

# Or with gosec directly
gosec -conf .gosec.json ./...
```

#### Configuration

Security scan configuration is in `.gosec.json`:

- Excludes test files
- Excludes generated SQLC code
- Excludes known false positives
- Focuses on high-severity issues

### Security Checklist for Contributors

Before submitting a PR, ensure:

- [ ] No hardcoded credentials
- [ ] Request body size limits on form handlers
- [ ] Path validation for file operations
- [ ] Secure file permissions (0600/0750)
- [ ] Input validation on all user inputs
- [ ] Security headers configured
- [ ] No sensitive data in logs
- [ ] SQL injection prevention (parameterized queries)
- [ ] XSS prevention (output encoding)
- [ ] Authentication checks in place

### Known Limitations

The following exclusions are configured in `.gosec.json` with justification:

| Rule | File/Path | Justification |
|------|-----------|---------------|
| G101 | `internal/db/core.sql.go` | Generated SQL queries (safe) |
| G101 | `internal/platform/secrets/manager.go` | Secret type names, not values |
| G404 | `internal/features/jobs/worker/processor.go` | Random for jitter (non-crypto) |
| G115 | Multiple files | Integer conversions are safe in context |
| G704 | `internal/platform/httpclient/client.go` | SSRF not applicable (internal calls) |

### Incident Response

If a security incident occurs:

1. **Immediate**: Disable affected feature
2. **Within 24h**: Assess impact and scope
3. **Within 48h**: Notify affected users
4. **Within 7 days**: Deploy fix
5. **Post-incident**: Document and improve controls

### Security Resources

- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [Go Security Best Practices](https://go.dev/doc/security)
- [Gosec Documentation](https://github.com/securego/gosec)

### Contact

For security-related questions or concerns, please contact the maintainers.

---

**Last Updated:** March 2, 2026
