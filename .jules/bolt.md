# Bolt's Journal - Vagabond AI

## 2025-05-14 - Sequential AI Service Calls
**Learning:** Independent AI service calls (itinerary generation and destination image generation) in `PlanCreator.tsx` were being executed sequentially, leading to cumulative latency that is the sum of both calls.
**Action:** Parallelize independent asynchronous service calls using `Promise.all` to reduce total wait time to the duration of the longest single call.
