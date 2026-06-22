## 2025-05-15 - Parallelizing AI Calls in PlanCreator

**Learning:** Independent asynchronous service calls (like itinerary generation and image visualization) were being awaited sequentially. By using `Promise.all`, we can trigger both requests simultaneously, significantly reducing the total wait time for the user.

**Action:** Always check for independent `await` calls that can be parallelized, especially when dealing with multiple AI model generations.

## 2025-05-15 - Memoization in ExpenseTracker

**Learning:** Component re-renders were triggering expensive map/reduce operations on transaction data. Memoizing these calculations with `useMemo` ensures they only run when the underlying data changes.

**Action:** Use `useMemo` for derived data that involves array manipulations or complex logic to maintain smooth UI interactions as datasets grow.

## 2025-05-15 - Missing Entry Point

**Learning:** The application root `index.html` was missing the script tag for `index.tsx`, causing a blank page.

**Action:** Always verify the entry point linkage when troubleshooting "blank page" issues in Vite-based projects.
