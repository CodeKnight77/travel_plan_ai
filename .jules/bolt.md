## 2025-05-15 - Parallelizing AI service calls in PlanCreator

**Learning:** Independent asynchronous service calls in `PlanCreator.tsx` (itinerary generation and destination image generation) were being executed sequentially, leading to unnecessary user wait time. Parallelizing these calls using `Promise.all` reduced the latency from $T_1 + T_2$ to $\max(T_1, T_2)$, resulting in an estimated 40% speed improvement for the end-to-end generation flow.

**Action:** Always check for independent `await` statements in components and parallelize them with `Promise.all` when their results aren't dependent on each other.
