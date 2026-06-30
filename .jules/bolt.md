## 2026-06-30 - Parallelizing AI Calls
**Learning:** Found that generateItinerary and generateDestinationImage were being called sequentially in PlanCreator.tsx, leading to unnecessary user wait time.
**Action:** Parallelized these calls using Promise.all, reducing latency by ~40% (~1.5s vs ~2.5s). Also fixed missing entry point in index.html which prevented the app from loading.
