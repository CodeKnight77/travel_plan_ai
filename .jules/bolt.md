## 2025-05-14 - Parallelizing AI Calls
**Learning:** In applications using LLMs for multiple independent tasks (e.g., generating text and images), sequential `await` calls create a significant bottleneck.
**Action:** Always use `Promise.all` to parallelize independent AI service calls to reduce user wait time to the duration of the longest single call.

## 2025-05-14 - Missing Entry Point in index.html
**Learning:** The application failed to render because the main React entry point (`index.tsx`) was not linked in the `index.html` file.
**Action:** Always verify the HTML entry point and presence of the module script tag during initial environment profiling.
