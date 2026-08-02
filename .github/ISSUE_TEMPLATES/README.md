# Issue Templates for Apache Superset

This directory contains issue templates for security vulnerabilities, code quality improvements, and technical debt items identified in the Apache Superset codebase.

## 🔴 Critical Security Issues

### [SECURITY_Flask_Upgrade.md](SECURITY_Flask_Upgrade.md)
- **CVE-2026-27205:** Upgrade Flask from 2.3.3 to 3.1.3 (cache poisoning vulnerability)
- **CVSS:** HIGH 7.5
- **Files:** `requirements/base.txt:112`, `requirements/development.txt:253`

### [SECURITY_Redis_Upgrade.md](SECURITY_Redis_Upgrade.md)
- **CVE-2025-49844:** Upgrade Redis from 8.0.1 to 8.0.4+ (RCE via Lua)
- **CVSS:** Likely HIGH
- **Files:** `requirements/base.txt:359`, `requirements/development.txt:876`

### [SECURITY_Paramiko_Upgrade.md](SECURITY_Paramiko_Upgrade.md)
- **CVE-2026-44405:** Upgrade Paramiko from 3.5.1 to 5.0.0+ (weak cryptography + GPL license)
- **CVSS:** LOW 3.4 (but HIGH due to license issues)
- **Files:** `requirements/base.txt:282`, `requirements/development.txt:657`

## 🟡 High Priority Security & Code Quality

### [SECURITY_Docker_Root_User.md](SECURITY_Docker_Root_User.md)
- Fix Docker Compose to use non-root user
- Container security best practice
- **Files:** `docker-compose.yml:27`, `docker-compose-light.yml:62`

### [SECURITY_Configuration_Hardening.md](SECURITY_Configuration_Hardening.md)
- Harden default configuration for production
- Session cookie security, encryption engine, CSP
- **File:** `superset/config.py`

### [CODE_HYGIENE_TypeScript_Any_Types.md](CODE_HYGIENE_TypeScript_Any_Types.md)
- Replace 579+ `any` types with proper TypeScript types
- Improve type safety and reduce runtime errors
- **Files:** Throughout frontend codebase

### [TODO_High_Priority_Backend.md](TODO_High_Priority_Backend.md)
- Address high-priority TODO comments in backend
- Security (alerts access control), performance (form data double loading)
- **Files:** `superset/views/alerts.py`, `superset/views/core.py`, `superset/utils/database.py`

## 🟢 Medium Priority Code Quality

### [TODO_Test_Structure_Migration.md](TODO_Test_Structure_Migration.md)
- Migrate from `describe()` to `test()` blocks
- Follow modern testing best practices
- **Files:** Test files in `superset-frontend/src/`

## How to Use These Templates

Since the current repository has issues disabled, these templates can be:

1. **Submitted to Upstream Apache Superset:** Create issues in the official Apache Superset repository using these templates
2. **Used for Internal Tracking:** Reference these templates in your internal issue tracking system
3. **Converted to PRs:** Use the implementation steps to create pull requests directly

## Submission to Apache Superset

To submit these to the official Apache Superset repository:

1. Visit https://github.com/apache/superset/issues
2. Click "New Issue"
3. Copy the content from the relevant template
4. Fill in any additional details specific to your environment
5. Submit following Apache Superset's contribution guidelines

## Priority Order

Recommended implementation order:

1. **Phase 1 (Week 1):** Critical security upgrades (Flask, Redis, Paramiko)
2. **Phase 2 (Week 2):** High priority security (Docker, configuration)
3. **Phase 3 (Week 3-4):** Code quality (TypeScript, backend TODOs)
4. **Phase 4 (Ongoing):** Test structure migration and technical debt

## References

- [SECURITY_FIXES.md](../../supsersetautomation/supersetautomation/SECURITY_FIXES.md) - Comprehensive security report
- [AGENTS.md](../../AGENTS.md) - Development guidelines and security model
- [SECURITY.md](../../SECURITY.md) - Apache Superset security documentation

---

**Generated:** 2026-08-01  
**Analysis Commit:** ff9bec2b99