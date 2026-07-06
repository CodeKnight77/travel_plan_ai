## 2025-05-15 - Parallelizing AI Service Calls
**Learning:** Independent asynchronous AI service calls (like generating an itinerary and a destination image) were being awaited sequentially, causing unnecessary cumulative latency. By using `Promise.all`, the total wait time is reduced to the duration of the longest call, significantly improving the perceived responsiveness of the application.
**Action:** Always identify independent asynchronous operations that can be executed concurrently to minimize latency in AI-driven features.
