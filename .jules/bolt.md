## 2025-05-15 - Parallelizing Independent AI Service Calls

**Learning:** In applications utilizing multi-modal AI or multiple specialized AI services, sequential execution of independent requests creates significant user-facing latency. Parallelizing these calls can reduce the wait time to the duration of the slowest single request.

**Action:** Always identify independent asynchronous operations (e.g., text generation vs. image generation) and utilize `Promise.all` to execute them concurrently, improving perceived application performance.
