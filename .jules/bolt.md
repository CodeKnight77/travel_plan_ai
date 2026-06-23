## 2025-05-15 - Parallelizing AI Calls & Entry Point Verification
**Learning:** In applications using multi-modal AI services, independent calls (like itinerary generation and image creation) can be parallelized to significantly reduce user wait time. Additionally, always verify the entry point (e.g., `<script type="module">` in `index.html`) when a React/Vite app fails to load.
**Action:** Use `Promise.all` for concurrent independent async operations and include entry point checks in initial project profiling.

## 2025-05-15 - Memoization for Data Viz
**Learning:** Components using data visualization libraries like Recharts often perform expensive calculations (filtering/reducing) on every render.
**Action:** Apply `useMemo` to expensive data transformations to ensure smooth UI performance during state updates.
