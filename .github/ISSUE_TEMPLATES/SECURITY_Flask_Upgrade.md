# Security: Upgrade Flask to 3.1.3 to fix CVE-2026-27205

## Summary
Upgrade Flask from 2.3.3 to 3.1.3 to address critical cache poisoning vulnerability (CVE-2026-27205).

## Vulnerability Details
- **CVE ID:** CVE-2026-27205
- **CVSS Score:** CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N (HIGH 7.5)
- **Impact:** Missing Vary: Cookie header allows cache poisoning - responses containing user-specific data may be cached and served to other users
- **Current Version:** 2.3.3
- **Target Version:** 3.1.3

## Files to Update
- `requirements/base.txt:112`
- `requirements/development.txt:253`

## Breaking Changes
Flask 3.x has breaking changes from 2.x. Need to verify compatibility with:
- Flask-AppBuilder
- Authentication flows
- Caching behavior

## Implementation Steps
1. Update Flask version in requirements files
2. Run `make requirements` to regenerate dependencies
3. Test authentication flows thoroughly
4. Test caching behavior
5. Update Flask-AppBuilder if compatibility issues arise
6. Run full test suite

## Testing
```bash
# Update requirements
sed -i '' 's/flask==2.3.3/flask==3.1.3/g' requirements/base.txt
sed -i '' 's/flask==2.3.3/flask==3.1.3/g' requirements/development.txt

# Regenerate requirements
make requirements

# Run tests
pytest
cd superset-frontend && npm run test
```

## Priority
🔴 CRITICAL - Security vulnerability requiring immediate action

## References
- [CVE-2026-27205](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-27205)
- [Flask 3.0 Release Notes](https://flask.palletsprojects.com/en/3.0.x/changes/)
- [Flask Security Documentation](https://flask.palletsprojects.com/en/3.0.x/security/)