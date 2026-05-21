# Bolt's Performance Journal

This journal tracks critical performance learnings and optimizations for Vagabond AI.

## Philosophy
- Speed is a feature
- Every millisecond counts
- Measure first, optimize second
- Don't sacrifice readability for micro-optimizations

## Learnings

## 2025-05-21 - Parallelizing AI Service Calls
**Learning:** Independent AI service calls (like itinerary generation and image generation) in `PlanCreator.tsx` were previously sequential, leading to high perceived latency. Parallelizing them with `Promise.all` reduced the total wait time to the duration of the slowest call, approximately halving the wait time for the user.
**Action:** Always check for independent asynchronous operations that can be executed concurrently with `Promise.all`.

## 2025-05-21 - Application Entry Point in index.html
**Learning:** The application was missing an explicit `<script type="module" src="/index.tsx"></script>` tag in `index.html`. While some environments might handle this, it caused issues with frontend verification tools (Playwright) where the app wouldn't mount correctly, leading to blank screenshots.
**Action:** Ensure the React entry point is explicitly defined in `index.html` for robust mounting across all environments.
