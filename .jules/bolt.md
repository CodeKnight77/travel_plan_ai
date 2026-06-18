## 2025-05-14 - Parallelizing Independent AI Service Calls
**Learning:** In multi-modal AI applications, generating text and images sequentially creates a significant bottleneck. Overlapping these calls using `Promise.all` reduces total latency to the duration of the slowest request.
**Action:** Always identify independent asynchronous operations and execute them in parallel to improve perceived performance.

## 2025-05-14 - Application Entry Point Missing in index.html
**Learning:** The base repository might have an incomplete `index.html` missing the `<script type="module" src="/index.tsx"></script>` tag, leading to a blank page.
**Action:** Verify the entry point connection in `index.html` early in the exploration phase if frontend verification is required.
