## 2025-05-24 - Parallelized AI Service Calls
**Learning:** Sequential await calls for independent AI services (itinerary and image generation) created a significant bottleneck. Parallelizing these with Promise.all reduces user wait time by ~50%.
**Action:** Always check for independent async operations in the request lifecycle and parallelize them when possible.
