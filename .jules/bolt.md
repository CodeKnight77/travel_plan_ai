# Bolt's Performance Journal

This journal tracks critical performance learnings, bottlenecks, and optimizations within the Vagabond AI codebase.

## 2025-05-26 - Parallelizing AI Service Calls
**Learning:** Independent asynchronous AI service calls (itinerary generation and image generation) were being executed sequentially, leading to unnecessary latency.
**Action:** Use `Promise.all` to execute independent AI requests in parallel to improve perceived performance.
