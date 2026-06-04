## 2025-05-15 - Parallel AI Call Optimization
**Learning:** Independent AI service calls (itinerary generation and image generation) were being executed sequentially, leading to high perceived latency for the user. Parallelizing them using `Promise.all` reduced the total wait time from ~2.5s to ~1.5s (in a simulated environment), a roughly 40% improvement.
**Action:** Always identify independent asynchronous operations and execute them in parallel. Use `console.time` and automated Playwright scripts to verify latency reductions.

## 2025-05-15 - React Render Optimization
**Learning:** The Expense Tracker's chart data and total sum were being recalculated on every render, even when irrelevant state (like currency selection) changed.
**Action:** Use `useMemo` for derived data that depends on large arrays or complex calculations.
