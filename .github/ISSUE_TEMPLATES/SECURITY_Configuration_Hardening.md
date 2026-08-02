# Security: Harden Default Configuration for Production

## Summary
Update default security configuration in `superset/config.py` to use secure defaults for production deployments.

## Issues to Address

### 1. Session Cookie Security
**Location:** `superset/config.py:2767`
**Current:** `SESSION_COOKIE_SECURE = False`
**Issue:** Allows session cookies over HTTP, vulnerable to interception
**Impact:** Session hijacking risk in non-HTTPS environments

**Proposed Fix:**
```python
SESSION_COOKIE_SECURE = os.environ.get("SUPERSET_SESSION_COOKIE_SECURE", "false").lower() == "true"
```

### 2. Encryption Engine Default
**Location:** `superset/config.py:353`
**Current:** `SQLALCHEMY_ENCRYPTED_FIELD_ENGINE: Literal["aes", "aes-gcm"] = "aes"`
**Issue:** Uses AES-CBC (unauthenticated encryption) instead of AES-GCM
**Impact:** AES-CBC vulnerable to padding oracle attacks

**Proposed Fix:**
```python
SQLALCHEMY_ENCRYPTED_FIELD_ENGINE: Literal["aes", "aes-gcm"] = os.environ.get(
    "SUPERSET_ENCRYPTION_ENGINE", "aes-gcm"
)
```

### 3. Talisman CSP Configuration
**Location:** `superset/config.py:2660-2758`
**Issues:**
- `force_https = False` in development
- `session_cookie_secure = False` in Talisman config
- unsafe-inline and unsafe-eval in CSP

**Proposed Fix:**
```python
# Force HTTPS in production
FORCE_HTTPS = os.environ.get("SUPERSET_FORCE_HTTPS", "false").lower() == "true"

# Remove unsafe-inline/unsafe-eval from production CSP
```

## Implementation Strategy

### Phase 1: Environment-Based Configuration
1. Make security settings configurable via environment variables
2. Default to secure values for production
3. Maintain development-friendly defaults for local dev

### Phase 2: Migration Guide
1. Document breaking changes for existing deployments
2. Provide migration steps for encrypted fields
3. Add warnings for insecure configurations

### Phase 3: Documentation
1. Update production deployment guide
2. Add security configuration checklist
3. Document environment variable requirements

## Security Benefits
- HTTPS enforcement by default in production
- Authenticated encryption (AES-GCM) by default
- Stronger Content Security Policy
- Reduced attack surface for session hijacking
- Protection against padding oracle attacks

## Testing
```bash
# Test with secure defaults
export SUPERSET_SESSION_COOKIE_SECURE=true
export SUPERSET_ENCRYPTION_ENGINE=aes-gcm
export SUPERSET_FORCE_HTTPS=true

# Run application
pytest
cd superset-frontend && npm run test

# Verify configuration
curl -I https://localhost:8088
# Check for Secure flag in Set-Cookie header
```

## Migration Notes
- Existing encrypted fields may need re-encryption when switching from AES to AES-GCM
- Document the authenticated-encryption SIP migration process
- Provide rollback procedure if issues arise

## Priority
🟡 HIGH - Production security hardening

## References
- [Flask Security Documentation](https://flask.palletsprojects.com/en/3.0.x/security/)
- [OWASP Session Management](https://owasp.org/www-community/controls/Secure_Session_Management)
- [CSP Best Practices](https://owasp.org/www-project-web-security-testing-guide/)