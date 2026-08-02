# Security: Upgrade Paramiko to 5.0.0+ to fix CVE-2026-44405

## Summary
Upgrade Paramiko from 3.5.1 to 5.0.0+ to address weak cryptography vulnerability (CVE-2026-44405) and GPL license compatibility issues.

## Vulnerability Details
- **CVE ID:** CVE-2026-44405
- **CVSS Score:** CVSS:3.1/AV:A/AC:H/PR:N/UI:N/S:C/C:N/I:L/A:N (LOW 3.4)
- **Impact:** SHA-1 algorithm allowed in rsakey.py (weak cryptographic algorithm)
- **Current Version:** 3.5.1
- **Target Version:** 5.0.0+

## Additional Issues
- **License Problem:** GPL license incompatible with Apache 2.0 in some distributions
- **Breaking Changes:** DSSKey removed in 4.0, may break sshtunnel compatibility

## Files to Update
- `requirements/base.txt:282`
- `requirements/development.txt:657`

## Implementation Steps
1. Test with paramiko 5.0.0 in isolated environment
2. If sshtunnel breaks, evaluate LGPL alternatives:
   - ssh2-python3
   - pylibssh
3. Consider legal review for GPL usage
4. Refactor SSH tunneling code if needed
5. Update requirements files
6. Run full test suite

## Alternative Approach
If GPL license is a concern, consider replacing paramiko entirely with LGPL alternatives.

## Testing
```bash
# Update requirements
sed -i '' 's/paramiko==3.5.1/paramiko==5.0.0/g' requirements/base.txt
sed -i '' 's/paramiko==3.5.1/paramiko==5.0.0/g' requirements/development.txt

# Regenerate requirements
make requirements

# Run tests
pytest
cd superset-frontend && npm run test
```

## Priority
🔴 CRITICAL - Security vulnerability + license compatibility issue

## References
- [CVE-2026-44405](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2026-44405)
- [Paramiko 5.0.0 Release Notes](https://www.paramiko.org/changelog.html)
- [GPL vs Apache 2.0 Compatibility](https://www.apache.org/licenses/GPL-compatibility.html)