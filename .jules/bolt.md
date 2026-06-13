## 2025-05-15 - Parallelizing AI Service Calls

**Learning:** Independent asynchronous AI service calls (like text generation and image generation) in 'PlanCreator.tsx' were being executed sequentially, doubling the perceived latency for the user. Measured baseline showed ~2.5s for mock 1.5s and 1.0s delays.

**Action:** Orchestrate independent AI calls using 'Promise.all' to achieve parallel execution. This reduced wait time to the duration of the longest single call (~1.5s), resulting in a ~40% speed improvement.

## 2025-05-15 - Memoizing Expensive Computations

**Learning:** React components like 'ExpenseTracker.tsx' that handle frequent state updates (e.g., typing in a text field) can suffer from performance degradation if expensive data transformations or chart data calculations are performed on every render cycle.

**Action:** Use 'useMemo' to wrap intensive calculations, ensuring they only re-run when their specific dependencies (like the 'expenses' array or 'exchangeRate') actually change. This keeps the UI responsive even during rapid user input.
