## 2025-05-15 - Parallelizing AI Calls & Memoization

**Learning:** Measured performance impact of parallelizing independent AI service calls (itinerary generation and image generation) showed a significant reduction in total wait time for the user. Additionally, memoizing derived data in the Expense Tracker prevents redundant O(N) operations on every re-render.

**Action:** Always check for independent asynchronous operations that can be parallelized with `Promise.all`. Audit expensive array transformations in render paths for memoization opportunities.

## 2025-05-15 - Missing Entry Point in index.html

**Learning:** The application was failing to render because `index.html` lacked the `<script type="module" src="/index.tsx"></script>` tag, despite being a Vite project. This led to a blank page and timeout in Playwright.

**Action:** If the app fails to load or shows a blank page, verify the entry point script in `index.html` immediately.
