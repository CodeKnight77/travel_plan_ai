## 2025-05-14 - Parallelized AI Generation & Entry Point Fix

**Learning:** The application was performing sequential awaits on independent Gemini AI service calls (itinerary generation and destination image generation), leading to unnecessary latency. Additionally, the React application failed to mount because the `index.html` was missing an explicit `<script type="module" src="/index.tsx"></script>` entry point, despite having a `#root` div.

**Action:** Always parallelize independent asynchronous operations using `Promise.all` to minimize total latency. Ensure that the entry point script is correctly referenced in `index.html` when working with Vite projects that do not use the default `main.tsx` or have unconventional root structures.
