## 2025-06-02 - Parallel AI Call Optimization
**Learning:** Sequential execution of independent AI service calls (itinerary generation and image generation) created a significant bottleneck in user-perceived performance, adding over 1 second of unnecessary latency.
**Action:** Always identify independent asynchronous operations and execute them in parallel using `Promise.all`. Added `console.time` instrumentation to monitor these critical paths in production.
