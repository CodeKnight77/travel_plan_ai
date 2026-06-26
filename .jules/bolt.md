# Bolt's Performance Journal ⚡

## 2025-05-14 - Initial Performance Assessment
**Learning:** The `PlanCreator` component sequentially awaits two independent AI service calls (`generateItinerary` and `generateDestinationImage`). This creates a cumulative latency bottleneck where the user has to wait for both calls to finish one after the other.
**Action:** Parallelize independent asynchronous operations using `Promise.all` to reduce total wait time to the duration of the longest single call.
