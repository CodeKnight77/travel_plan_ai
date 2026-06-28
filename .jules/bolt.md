## 2025-05-15 - Parallelizing Independent AI Service Calls

**Learning:** Independent asynchronous operations, such as calling different AI models for itinerary text and destination images, can significantly bottleneck the user experience if executed sequentially. In this application, `generateItinerary` and `generateDestinationImage` are independent and can be safely parallelized.

**Action:** Always identify independent asynchronous tasks and use `Promise.all` to execute them concurrently. This is especially critical for AI-driven applications where network latency and model processing times are high. Document such optimizations in the README to highlight performance considerations.
