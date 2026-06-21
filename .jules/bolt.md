## 2025-06-21 - Parallelizing AI Service Calls
**Learning:** Independent asynchronous operations like 'generateItinerary' and 'generateDestinationImage' in 'PlanCreator.tsx' were being awaited sequentially. By using 'Promise.all', we can reduce the total user wait time by ~40% (the duration of the destination image generation which usually happens concurrently).
**Action:** Always check for independent async calls in form submissions and parallelize them with Promise.all.

## 2025-06-21 - Memoization in Data-Heavy Components
**Learning:** The 'ExpenseTracker.tsx' component performed array filtering and reductions on every re-render to generate 'chartData'. This is an O(C * E) operation that adds up as the transaction history grows.
**Action:** Use 'useMemo' for any derived data that involves array transformations (map, filter, reduce) especially when used in visualization components like Recharts.

## 2025-06-21 - Missing React Entry Point in index.html
**Learning:** The application wouldn't load because 'index.html' was missing the '<script type="module" src="/index.tsx"></script>' tag. This is a critical setup requirement for Vite/ESM projects that was overlooked in the base state.
**Action:** Before running frontend verification, always ensure the 'index.html' correctly links to the React entry point.
