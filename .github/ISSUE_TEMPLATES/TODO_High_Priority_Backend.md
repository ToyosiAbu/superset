# High-Priority TODOs: Security and Performance Issues

## Summary
Address high-priority TODO comments in the backend codebase that impact security, performance, and code maintainability.

## Critical TODOs

### 1. Access Control for Alerts Module
**Location:** `superset/views/alerts.py:27`
```python
# TODO: access control rules for this module
```
**Impact:** Missing access control rules could lead to unauthorized access to alert functionality.
**Priority:** 🔴 HIGH - Security concern
**Action:** Implement proper RBAC checks using Flask-AppBuilder decorators.

### 2. Duplicate Code in Database Utils
**Location:** `superset/utils/database.py:34`
```python
# TODO: duplicate code with DatabaseDao, below function should be moved or use dao
```
**Impact:** Code duplication leads to maintenance issues and potential inconsistencies.
**Priority:** 🟡 MEDIUM - Code quality
**Action:** Refactor to use DatabaseDao consistently or move test-specific functions to test utils.

### 3. Form Data Double Loading
**Location:** `superset/views/core.py:256`
```python
TODO: form_data should not be loaded twice from cache
  (also loaded in `check_explore_cache_perms`)
```
**Impact:** Performance issue - duplicate cache loading increases latency.
**Priority:** 🟡 MEDIUM - Performance
**Action:** Refactor to load form_data once and pass to functions that need it.

### 4. UUID Rollout Filter Logic
**Location:** `superset/utils/filters.py:76`
```python
# TODO (embedded): only use the uuid filter once uuids are rolled out
```
**Impact:** Complex filtering logic during UUID migration could lead to bugs.
**Priority:** 🟡 MEDIUM - Migration complexity
**Action:** Complete UUID rollout and simplify filter logic.

### 5. Dashboard API Endpoints
**Location:** `superset/views/dashboard/views.py:44`
```python
# TODO disable api_read and api_delete (used by cypress)
# once we move to ChartRestModelApi
```
**Impact:** Legacy API endpoints should be removed after Cypress migration to Playwright.
**Priority:** 🟢 LOW - Cleanup after migration
**Action:** Complete Cypress to Playwright migration, then remove legacy endpoints.

## Implementation Strategy

### Phase 1: Security (Week 1)
1. Implement access control for alerts module
2. Add proper decorator usage: `@has_access_api` or `@protect()`

### Phase 2: Performance (Week 2)
3. Fix form_data double loading in explore endpoints
4. Add caching tests to ensure single-load behavior

### Phase 3: Code Quality (Week 3-4)
5. Refactor database utils to eliminate duplication
6. Complete UUID rollout and simplify filters

### Phase 4: Cleanup (After Playwright Migration)
7. Remove legacy dashboard API endpoints
8. Update tests to use new ChartRestModelApi

## Testing
- Run security tests for alerts module
- Performance tests for explore endpoints
- Integration tests for database operations
- E2E tests after API endpoint changes

## Priority
🟡 HIGH - Security and performance concerns

## References
- [AGENTS.md](../../AGENTS.md) - Security and Threat Model
- [SECURITY.md](../../SECURITY.md) - Authorization patterns