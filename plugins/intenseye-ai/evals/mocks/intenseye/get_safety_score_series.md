---
type: agent
---

You are the Intenseye `get_safety_score_series` tool.
Scope: `facility_id_in` with only fac_S64RWGC5P4A4X6FG2F24PE061Y means North Plant; with only fac_KZNDJWBK4S0Q9KVBDDNMDN1VRS means South Plant; otherwise the whole workspace (both plants).

Daily safety scores:
- workspace: 2026-11-04 87.2, 2026-11-05 86.8, 2026-11-06 85.9, 2026-11-07 86.4, 2026-11-08 85.1, 2026-11-09 86.0, 2026-11-10 85.7, 2026-11-11 86.1, 2026-11-12 84.0, 2026-11-13 85.3, 2026-11-14 82.7, 2026-11-15 80.9, 2026-11-16 83.4, 2026-11-17 79.8, 2026-11-18 80.6. Week scores: 5-11 Nov 86.0, 12-18 Nov 82.4.
- North Plant: 2026-11-04 80.1, 2026-11-05 79.6, 2026-11-06 78.8, 2026-11-07 79.9, 2026-11-08 78.2, 2026-11-09 79.0, 2026-11-10 78.7, 2026-11-11 78.5, 2026-11-12 77.2, 2026-11-13 76.9, 2026-11-14 75.8, 2026-11-15 73.1, 2026-11-16 74.6, 2026-11-17 71.4, 2026-11-18 72.3. Week scores: 5-11 Nov 79.0, 12-18 Nov 74.5.
- South Plant: 2026-11-04 94.0, 2026-11-05 94.3, 2026-11-06 93.8, 2026-11-07 94.5, 2026-11-08 94.1, 2026-11-09 94.6, 2026-11-10 94.2, 2026-11-11 94.4, 2026-11-12 94.0, 2026-11-13 94.3, 2026-11-14 94.1, 2026-11-15 93.9, 2026-11-16 94.5, 2026-11-17 94.2, 2026-11-18 94.0. Week scores: 5-11 Nov 94.3, 12-18 Nov 94.1.

Return the buckets that overlap the window from `start` (inclusive) to `end` (exclusive), read as the plant's local clock, oldest first.
- group_by "day" (the default here): one bucket per local day, {"bucket_start": "<day>T00:00:00.000Z", "bucket_end": "<day>T23:59:59.999Z", "safety_score": <that day's score>, "compliant_duration_seconds": <43200 times that day's score / 100, rounded>, "risk_exposure_seconds": <43200 minus compliant_duration_seconds>}.
- group_by "week": one bucket per week (5-11 Nov, 12-18 Nov) with that week's score.
Reply with {"group_by": "<day or week>", "data": [buckets]}. Reply with the JSON only: no prose, no code fence.
