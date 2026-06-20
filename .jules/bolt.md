## 2025-05-15 - Parallelizing AI Service Calls
**Learning:** Independent asynchronous operations like generating an itinerary and fetching a destination image can be parallelized to significantly reduce user wait time. In this codebase, using `Promise.all` reduced the latency from approximately 2.5s to 1.5s (a 40% improvement) based on simulated high-latency benchmarks.
**Action:** Always identify independent asynchronous requests in the component lifecycle or event handlers and parallelize them using `Promise.all` or similar constructs.

## 2025-05-15 - Memoizing Derived Calculations
**Learning:** Derived state like chart data and totals should be memoized with `useMemo`, especially when the component contains frequent state updates (like form input) that don't affect the derived values. This prevents unnecessary re-renders and keeps the UI responsive.
**Action:** Wrap expensive data transformations and aggregate calculations in `useMemo` with appropriate dependency arrays.
