## 2025-05-14 - Parallelizing AI Service Calls
**Learning:** Independent asynchronous AI service calls (like generating an itinerary and an image) can be parallelized using `Promise.all` to significantly reduce total user wait time. In this codebase, it reduced wait time by the duration of the shorter call, effectively cutting it by ~40-50% depending on the model's response time.
**Action:** Always look for independent `await` calls that can be grouped into a `Promise.all` to improve perceived application speed.

## 2025-05-14 - Missing Entry Point in index.html
**Learning:** The React application was failing to load because the `<script type="module" src="/index.tsx"></script>` tag was missing from `index.html`.
**Action:** Ensure the entry point is correctly linked in the main HTML file when setting up or troubleshooting a Vite-based project.
