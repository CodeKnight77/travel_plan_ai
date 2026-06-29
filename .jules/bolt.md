## 2025-06-29 - Missing Entry Point in index.html
**Learning:** The React application may fail to render if the module script tag for the entry point (e.g., `index.tsx`) is missing from `index.html`.
**Action:** Always verify the presence of the entry point script tag in `index.html` during initial setup or when debugging a blank page.

## 2025-06-29 - Parallelize Independent AI Service Calls
**Learning:** Sequential `await` calls for independent AI services (like itinerary generation and image generation) create a performance bottleneck.
**Action:** Use `Promise.all` to execute independent AI service calls in parallel, reducing total latency by the duration of the faster call.
