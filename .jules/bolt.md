## 2026-07-01 - Parallelizing AI Calls
**Learning:** Sequential await calls for independent AI services (e.g., itinerary generation and image generation) significantly increase user-perceived latency. Parallelizing these calls with `Promise.all` can reduce wait time by ~40-50% in multi-modal LLM applications.
**Action:** Always check if multiple AI service calls can be parallelized during the same user action.

## 2026-07-01 - Missing Entry Point in index.html
**Learning:** The repository's base state might have a missing module script tag in `index.html`, leading to a blank page despite a complete React setup.
**Action:** Always verify the `index.html` entry point if the app fails to load or shows a blank screen.
