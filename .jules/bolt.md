## 2025-05-14 - Parallelizing Independent AI Service Calls
**Learning:** Independent asynchronous AI service calls (itinerary generation and image generation) in `PlanCreator.tsx` were being called sequentially, causing unnecessary wait time for the user. Parallelizing these calls using `Promise.all` reduces total latency to the duration of the longest request.
**Action:** Always identify independent asynchronous operations and use `Promise.all` to execute them concurrently, especially when dealing with high-latency external services like AI APIs.
