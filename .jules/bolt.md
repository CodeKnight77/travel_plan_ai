## 2025-06-16 - Parallelizing Independent AI Service Calls
**Learning:** Independent asynchronous AI service calls in 'PlanCreator.tsx' were being executed sequentially, doubling the user's wait time.
**Action:** Always use 'Promise.all' to parallelize independent network requests to Gemini or other services to minimize latency and improve perceived performance.
