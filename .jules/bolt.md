## 2025-05-14 - Parallelizing Independent AI Service Calls
**Learning:** In scenarios where multiple AI model calls (e.g., itinerary generation and image generation) do not depend on each other, executing them sequentially adds unnecessary latency equal to the sum of their individual response times.
**Action:** Always use `Promise.all` for independent asynchronous AI service calls to reduce total wait time to the duration of the slowest call.

## 2025-05-14 - Missing Entry Point in index.html
**Learning:** The React application may fail to render entirely if the `<script type="module">` entry point is missing from `index.html`, which can be overlooked during initial environment setup.
**Action:** Always verify the existence of the entry point script tag in `index.html` if the frontend appears blank or fails to load.
