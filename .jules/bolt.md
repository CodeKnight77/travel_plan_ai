## 2025-02-17 - Parallelizing AI Calls in PlanCreator
**Learning:** Independent asynchronous AI service calls (itinerary generation and image generation) were being executed sequentially, doubling the user's wait time.
**Action:** Use `Promise.all` for independent service calls to significantly reduce perceived latency.

## 2025-02-17 - Missing Entry Point in index.html
**Learning:** The repository's base state was missing the `<script type="module" src="/index.tsx"></script>` tag in `index.html`, resulting in a blank page on initial load.
**Action:** Always verify the entry point linkage when setting up or troubleshooting a Vite-based project.
