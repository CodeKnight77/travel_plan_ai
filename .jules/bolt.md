## 2025-05-14 - Parallelizing Independent AI Calls
**Learning:** Sequential `await` on independent AI service calls (like text generation and image generation) significantly increases perceived latency.
**Action:** Always use `Promise.all` when multiple independent async operations are needed to populate a view. This reduced latency from ~2056ms to ~1046ms in PlanCreator.tsx (with 1s simulated network delay).
