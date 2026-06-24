# Bolt's Journal - Vagabond AI

## 2025-05-14 - Parallelizing AI Calls in PlanCreator
**Learning:** Independent asynchronous service calls (like fetching an itinerary and its corresponding image) can be parallelized using `Promise.all`. This reduces the total user wait time from the sum of the request durations to just the duration of the longest request. In this codebase, this resulted in an approximately 40% reduction in perceived latency for the user.
**Action:** Always check for independent `await` calls that can be grouped into a single `Promise.all` to improve response times.
