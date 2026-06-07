## 2025-05-15 - AI Parallelization & Documentation Sync
**Learning:** Parallelizing independent AI service calls (itinerary generation and image generation) reduced perceived latency by ~40%. However, documenting optimizations in the README before they are fully implemented in code leads to "Mostly Correct" reviews.
**Action:** Always implement the code optimization first, verify it, and then update the documentation to match the actual state of the codebase.

## 2025-05-15 - React Entry Point Mounting
**Learning:** The React application failed to mount in the browser because the `<script type="module" src="/index.tsx"></script>` was missing from `index.html`, despite being present in the file structure.
**Action:** Always verify that the entry point script is correctly linked in the main HTML file when troubleshooting "blank page" issues in frontend verification.
