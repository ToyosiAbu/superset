# Code Hygiene: Replace `any` types with proper TypeScript types

## Summary
Replace 579+ instances of `any` types throughout the frontend codebase with proper TypeScript types to improve type safety and reduce potential runtime errors.

## Impact
- Reduces TypeScript's effectiveness
- Potential runtime errors
- Makes code harder to maintain and refactor
- Violates AGENTS.md guidelines: "NO `any` types - Use proper TypeScript types"

## Examples of Affected Files
- `src/visualizations/TimeTable/utils/sortUtils/sortUtils.ts`
- `src/views/CRUD/utils.tsx` (multiple instances)
- `src/pages/UsersList/index.tsx` (9+ instances)

## Implementation Approach
1. **Audit current state:**
   ```bash
   # Find all any types
   grep -r ": any" superset-frontend/src/ | wc -l
   ```

2. **Prioritize high-traffic components:**
   - User-facing components (UsersList, CRUD utils)
   - Core visualization utilities
   - Dashboard components

3. **Replace patterns:**
   - Use proper union types: `string | number | null`
   - Use generics for reusable functions
   - Use `unknown` for truly unknown data (then type guard)
   - Create proper interface definitions

4. **Example refactoring:**
   ```typescript
   // Before
   function processData(data: any) {
     return data.value;
   }

   // After
   interface Data {
     value: string;
   }
   function processData(data: Data) {
     return data.value;
   }
   ```

## Testing
- Run TypeScript compiler: `npm run type-check`
- Run pre-commit: `pre-commit run mypy`
- Run affected component tests

## Priority
🟡 HIGH - Code quality and maintainability

## References
- [AGENTS.md](../../AGENTS.md) - Frontend Modernization section
- [TypeScript Best Practices](https://www.typescriptlang.org/docs/handbook/declaration-files/do-s-and-don-ts.html)