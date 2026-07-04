# Bolt's Journal - Critical Learnings

## 2025-03-04 - Initializing Journal
**Learning:** Establishing a performance baseline is crucial before implementing optimizations.
**Action:** Use console.time or similar methods to measure bottlenecks.

## 2025-03-04 - Parallelizing AI Calls
**Learning:** Independent asynchronous operations like generateItinerary and generateDestinationImage can be parallelized to significantly reduce user wait time.
**Action:** Use Promise.all for independent AI service calls.

## 2025-03-04 - Missing Entry Point
**Learning:** The application was failing to load because index.html lacked a link to index.tsx.
**Action:** Always verify the entry point in index.html when setting up the environment.
