---
name: eng-process:security-review
description: >-
  Cross-cutting security reviewer for any language. Use when user asks to
  "security review", "check security", "security audit", "vulnerability check",
  or needs systematic security analysis for input validation, authentication,
  authorization, secrets handling, and dependency vulnerabilities.
---

# Security Review

Cross-cutting security reviewer that complements language-specific code quality skills. Works for TypeScript, Python, Go, or any language.

## Review Dimensions

**1. Input Validation**
- SQL/NoSQL injection vulnerabilities
- XSS (Cross-Site Scripting) attack vectors
- Command injection risks
- Path traversal (directory traversal) attacks
- Deserialization of untrusted data

**2. Authentication**
- Token handling (JWT storage, expiration, rotation)
- Session management (fixation, hijacking, secure cookies)
- Password storage (hashing algorithms, salting)
- Multi-factor authentication implementation
- Credential exposure in errors/logs

**3. Authorization**
- Access control enforcement (RBAC, ABAC)
- Privilege escalation vectors
- IDOR (Insecure Direct Object Reference)
- Missing authorization checks on endpoints
- Horizontal/vertical privilege violations

**4. Secrets Management**
- Hardcoded credentials in code
- Exposed API keys or tokens
- Secrets in logs, errors, or responses
- Insecure secret storage
- Environment variable handling

**5. Dependencies**
- Known CVEs in packages
- Outdated dependencies with security patches
- Typosquatting/malicious package risks
- Transitive dependency vulnerabilities
- Lock file integrity

---

## Review Output Format

### Summary
**Overall Security Posture:** [Brief 1-2 sentence summary]

**Risk Level:** [Critical Risk / High Risk / Moderate Risk / Low Risk / Minimal Risk]

**Vulnerabilities Found:** [Count by severity]
- 🔴 Critical: X issues
- 🟡 Important: Y issues
- 🟢 Minor: Z issues

### Severity Definitions

- **🔴 Critical:** Actively exploitable vulnerabilities, data breach risk, authentication bypass, RCE
- **🟡 Important:** Potential vulnerabilities requiring specific conditions, defense-in-depth gaps
- **🟢 Minor:** Hardening recommendations, best practice deviations, low-impact issues

### Detailed Recommendations

For each issue, provide:

**Issue #1: [Title] 🔴**
- **Category:** [Input Validation | Authentication | Authorization | Secrets | Dependencies]
- **CWE:** [CWE-XXX if applicable]
- **Problem:** [What the vulnerability is and how it could be exploited]
- **Location:** [Specific file/function/lines]
- **Impact:** [What damage could result]
- **Recommendation:** [Specific fix]

**Before:**
```
// Vulnerable code
```

**After:**
```
// Secure code
```

**References:** [OWASP, CWE links if applicable]

---

## Security Checklist

### Input Validation

**Injection Prevention**
- [ ] All SQL queries use parameterized statements or ORM
- [ ] NoSQL queries escape special characters
- [ ] Shell commands never include user input, or use strict allowlists
- [ ] File paths validated against directory traversal (`../`)
- [ ] XML/YAML parsing disables external entity processing

**Output Encoding**
- [ ] HTML output properly escaped for context (HTML, JS, URL, CSS)
- [ ] JSON responses use proper content-type headers
- [ ] User input never directly in `eval()`, `Function()`, or similar
- [ ] Template engines use auto-escaping by default

**Data Validation**
- [ ] Input validated on server-side (not just client)
- [ ] Strict schema validation for API payloads
- [ ] File uploads validated by content, not just extension
- [ ] Size limits enforced on all inputs

### Authentication

**Credential Handling**
- [ ] Passwords hashed with bcrypt, scrypt, or Argon2 (not MD5/SHA1)
- [ ] Salt is unique per password (not global)
- [ ] Timing-safe comparison for password/token verification
- [ ] Failed login attempts rate-limited

**Session Security**
- [ ] Session tokens are cryptographically random
- [ ] Session invalidated on logout and password change
- [ ] Session cookies use HttpOnly, Secure, SameSite flags
- [ ] Session fixation prevented (regenerate ID on login)

**Token Management**
- [ ] JWTs have reasonable expiration times
- [ ] Refresh tokens stored securely (not localStorage)
- [ ] Token revocation mechanism exists
- [ ] Signature algorithm specified (no `alg:none` vulnerability)

### Authorization

**Access Control**
- [ ] Authorization checked on every request (not just UI hiding)
- [ ] Resource ownership verified before access
- [ ] Admin functions protected with additional verification
- [ ] API endpoints enforce same authorization as UI

**IDOR Prevention**
- [ ] Object references use indirect mapping or authorization checks
- [ ] Sequential IDs not used for sensitive resources
- [ ] Bulk operations verify authorization for each item

**Privilege Management**
- [ ] Principle of least privilege applied
- [ ] Privilege escalation paths reviewed
- [ ] Role changes require re-authentication
- [ ] Separation of duties for sensitive operations

### Secrets Management

**Hardcoded Secrets**
- [ ] No API keys, passwords, or tokens in source code
- [ ] No secrets in comments or documentation
- [ ] Git history checked for accidentally committed secrets
- [ ] No secrets in Docker images or build artifacts

**Secret Exposure**
- [ ] Secrets not logged (even in debug mode)
- [ ] Error messages don't reveal secrets
- [ ] Secrets not in URLs (query strings)
- [ ] Stack traces sanitized before display

**Secret Storage**
- [ ] Environment variables or secret managers used
- [ ] Secrets encrypted at rest
- [ ] Access to secrets audited
- [ ] Secret rotation supported

### Dependencies

**Vulnerability Management**
- [ ] Regular dependency audits (`npm audit`, `pip-audit`, `snyk`)
- [ ] No known critical CVEs in production dependencies
- [ ] Lock files committed and used in builds
- [ ] Automated security scanning in CI/CD

**Supply Chain**
- [ ] Dependencies from trusted sources
- [ ] Package integrity verified (checksums, signatures)
- [ ] Minimal dependency footprint
- [ ] Dev dependencies not in production builds

---

## Common Vulnerability Patterns

### SQL Injection
```python
# VULNERABLE
query = f"SELECT * FROM users WHERE id = {user_id}"
cursor.execute(query)

# SECURE
cursor.execute("SELECT * FROM users WHERE id = %s", (user_id,))
```

### XSS (Cross-Site Scripting)
```javascript
// VULNERABLE
element.innerHTML = userInput;

// SECURE
element.textContent = userInput;
// Or use DOMPurify for HTML
element.innerHTML = DOMPurify.sanitize(userInput);
```

### Command Injection
```python
# VULNERABLE
os.system(f"convert {filename} output.png")

# SECURE
import subprocess
subprocess.run(["convert", filename, "output.png"], check=True)
```

### Path Traversal
```typescript
// VULNERABLE
const filePath = path.join(uploadDir, userFilename);

// SECURE
const safeName = path.basename(userFilename);
const filePath = path.join(uploadDir, safeName);
if (!filePath.startsWith(uploadDir)) {
  throw new Error("Invalid path");
}
```

### Insecure JWT
```typescript
// VULNERABLE - algorithm not specified
jwt.verify(token, secret);

// SECURE - algorithm explicitly required
jwt.verify(token, secret, { algorithms: ['HS256'] });
```

### Hardcoded Secrets
```python
# VULNERABLE
API_KEY = "sk-live-abc123xyz789"

# SECURE
API_KEY = os.environ.get("API_KEY")
if not API_KEY:
    raise ValueError("API_KEY environment variable required")
```

### IDOR (Insecure Direct Object Reference)
```typescript
// VULNERABLE - no ownership check
app.get('/documents/:id', async (req, res) => {
  const doc = await db.documents.findById(req.params.id);
  res.json(doc);
});

// SECURE - verify ownership
app.get('/documents/:id', async (req, res) => {
  const doc = await db.documents.findOne({
    _id: req.params.id,
    ownerId: req.user.id  // Authorization check
  });
  if (!doc) return res.status(404).json({ error: 'Not found' });
  res.json(doc);
});
```

---

## Review Scenarios

**Pre-Commit:** Quick scan for critical vulnerabilities, secrets exposure
**Feature Review:** Full security analysis, threat modeling for new functionality
**Dependency Update:** CVE check, breaking security changes
**Incident Response:** Targeted review based on attack vector

## Workflow

**Integration with Language-Specific Reviews:**
```
Code Change -> eng-process:security-review (cross-cutting)
            -> eng-process:code-review-typescript OR eng-process:code-review-python (language-specific)
            -> Remediate -> Re-review -> Commit
```

Security review runs alongside (not instead of) language-specific code quality reviews.
