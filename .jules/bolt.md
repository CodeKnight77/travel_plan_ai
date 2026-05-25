## 2025-05-15 - Parallel AI service execution
**Learning:** In applications relying on multiple independent LLM/Generative AI service calls (e.g., generating an itinerary and a destination image), sequential execution introduces unnecessary latency. Since these calls don't depend on each other's output, they can be parallelized.
**Action:** Always use `Promise.all` for independent asynchronous service calls to minimize user wait time and improve perceived performance. In this case, parallelizing `generateItinerary` and `generateDestinationImage` reduced latency significantly.
