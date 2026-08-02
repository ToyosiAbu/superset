# Test Structure: Migrate from describe() to test() blocks

## Summary
Migrate test files from deprecated `describe()` blocks to `test()` blocks following modern testing best practices and AGENTS.md guidelines.

## Impact
- Violates AGENTS.md testing guidelines: "Use `test()` instead of `describe()`"
- Goes against [avoid nesting when testing](https://kentcdodds.com/blog/avoid-nesting-when-youre-testing) principles
- Makes tests harder to read and maintain

## Affected Files
Examples found in codebase:
- `superset-frontend/src/visualizations/TimeTable/utils/valueCalculations/valueCalculations.test.ts` (5 instances)
- `superset-frontend/src/visualizations/TimeTable/utils/sparklineHelpers/sparklineHelpers.test.ts` (3 instances)

## Current Pattern
```typescript
// eslint-disable-next-line no-restricted-globals -- TODO: Migrate from describe blocks
describe('valueCalculations', () => {
  // eslint-disable-next-line no-restricted-globals -- TODO: Migrate from describe blocks
  describe('calculateTimeValue', () => {
    test('should calculate diff comparison correctly', () => {
      // test code
    });
  });
});
```

## Target Pattern
```typescript
test('valueCalculations: calculateTimeValue should calculate diff comparison correctly', () => {
  // test code
});

test('valueCalculations: calculateContribution should calculate contribution correctly', () => {
  // test code
});
```

## Implementation Steps

### Phase 1: Audit
1. Find all describe blocks:
   ```bash
   grep -r "describe(" superset-frontend/src/ --include="*.test.ts" --include="*.test.tsx"
   ```

### Phase 2: Migration Strategy
1. Flatten nested describe blocks into descriptive test names
2. Combine context from describe blocks into test names
3. Remove eslint-disable comments
4. Ensure tests remain independent

### Phase 3: Example Migration
**Before:**
```typescript
describe('sparklineHelpers', () => {
  describe('getSparklineTextWidth', () => {
    test('should return a positive number for text width', () => {
      expect(getSparklineTextWidth('test')).toBeGreaterThan(0);
    });
  });
});
```

**After:**
```typescript
test('sparklineHelpers: getSparklineTextWidth should return a positive number for text width', () => {
  expect(getSparklineTextWidth('test')).toBeGreaterThan(0);
});
```

## Testing
- Run affected test files: `npm run test -- <file>`
- Ensure all tests still pass
- Run full test suite: `npm run test`
- Check for any test isolation issues

## Priority
🟡 MEDIUM - Code quality and testing standards

## Benefits
- Improved test readability
- Better test isolation
- Follows modern testing best practices
- Removes eslint-disable comments
- Aligns with AGENTS.md guidelines

## References
- [AGENTS.md](../../AGENTS.md) - Testing Strategy Migration section
- [Avoid Nesting When Testing](https://kentcdodds.com/blog/avoid-nesting-when-youre-testing)
- [React Testing Library Guidelines](https://kentcdodds.com/blog/common-mistakes-with-react-testing-library)