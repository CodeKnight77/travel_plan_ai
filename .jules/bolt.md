## 2025-05-15 - Parallel AI Execution
**Learning:** Parallelizing independent asynchronous service calls (like Gemini API calls) significantly reduces perceived latency and improves the user experience without adding significant complexity.
**Action:** Always identify independent `await` calls in event handlers and wrap them in `Promise.all` to establish a faster critical path.
