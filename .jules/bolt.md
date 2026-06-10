## 2025-05-14 - Parallelize Independent AI Service Calls
**Learning:** Sequential execution of independent asynchronous AI service calls (e.g., itinerary generation and image generation) significantly increases user wait time.
**Action:** Use `Promise.all` to parallelize independent service calls, reducing perceived latency by the duration of the shorter call (approx. 40-50% in this application).
