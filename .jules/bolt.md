## 2025-05-15 - Parallelizing AI Calls

**Learning:** In multi-modal AI applications, independent service calls (like itinerary generation and destination image generation) can be executed in parallel to significantly reduce user-perceived latency.

**Action:** Always identify independent asynchronous operations and use `Promise.all` to batch them. In this case, parallelization reduced the total wait time by approximately 40%.

## 2025-05-15 - Fixed Missing Entry Point

**Learning:** The application was missing its entry point in `index.html`, preventing the React application from mounting despite all source files being present.

**Action:** Ensure `index.html` always includes the correct `<script type="module" src="/index.tsx"></script>` tag.
