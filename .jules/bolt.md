# Bolt's Journal - Critical Learnings Only

## 2025-05-22 - Sequential AI Call Bottleneck
**Learning:** The `PlanCreator` component was making sequential async calls to `generateItinerary` and `generateDestinationImage`, leading to a total latency that is the sum of both calls. Since these calls are independent, they can be parallelized.
**Action:** Use `Promise.all` to execute independent AI service calls concurrently to reduce overall wait time for the user.
**Measurement:** Parallelizing the calls reduced latency from ~2507ms to ~1502ms (approx. 40% improvement) in a simulated environment with 1.5s and 1.0s delays.
