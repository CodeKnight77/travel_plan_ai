## 2025-05-30 - Parallel AI Execution & Memoization
**Learning:** Sequential await calls for independent AI services (like itinerary generation and image synthesis) create unnecessary latency. Parallelizing them with Promise.all significantly improves user experience. Additionally, lifting static constants and using useMemo in React prevents redundant allocations and calculations in data-heavy components like charts.
**Action:** Always check for independent async calls that can be parallelized and identify static data within components that can be hoisted or memoized.
