# Security: Upgrade Redis to 8.0.4+ to fix CVE-2025-49844

## Summary
Upgrade Redis from 8.0.1 to 8.0.4+ to address remote code execution vulnerability (CVE-2025-49844).

## Vulnerability Details
- **CVE ID:** CVE-2025-49844
- **CVSS Score:** Not fully scored (likely HIGH)
- **Impact:** Lua use-after-free may lead to remote code execution for authenticated users with Lua script access
- **Current Version:** 8.0.1
- **Target Version:** 8.0.4+

## Files to Update
- `requirements/base.txt:359`
- `requirements/development.txt:876`

## Breaking Changes
Minimal (point release).

## Implementation Steps
1. Update Redis version in requirements files
2. Run `make requirements` to regenerate dependencies
3. Test Redis caching functionality
4. Test pub/sub functionality
5. Verify no breaking changes in Redis client library
6. Run full test suite

## Testing
```bash
# Update requirements
sed -i '' 's/redis==8.0.1/redis==8.0.4/g' requirements/base.txt
sed -i '' 's/redis==8.0.1/redis==8.0.4/g' requirements/development.txt

# Regenerate requirements
make requirements

# Run tests
pytest
cd superset-frontend && npm run test
```

## Priority
🔴 CRITICAL - Security vulnerability requiring immediate action

## References
- [CVE-2025-49844](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2025-49844)
- [Redis 8.0.4 Release Notes](https://github.com/redis/redis/releases/tag/8.0.4)