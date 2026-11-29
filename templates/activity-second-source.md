Private once filled in. Used only when a second platform is connected (for
example the watch maker's own) and the profile asks for it. These files live
in athlete/activities/ beside the main activity file and are never committed.
The agent writes them; you do not need to copy this file.
File name: YYYY-MM-DD-sport-platform-id.md, for example
2027-01-05-run-garmin-20000000001.md. The example below is invented.

# Tuesday 5 January 2027: Morning Run (Garmin)

Source: Garmin Connect, activity 20000000001. Fetched 2027-01-05. Values as
returned by Garmin; times and rounding are formatted from them. Not edited by
hand.
Same session on Strava: activity 10000000001. Laps are in the Strava file.

## Summary

| Field | Value |
| --- | --- |
| Type | running |
| Event type | uncategorized |
| Start (local) | 2027-01-05 07:10 |
| Distance | 6.10 km |
| Timer duration | 40:07 |
| Moving time | 40:05 |
| Elapsed time | 40:20 |
| Average heart rate | 141 |
| Max heart rate | 160 |
| Elevation gain | 22 m |
| Elevation loss | 20 m |

The summary repeats a few values from the main file so the two can be matched.
Where the platforms disagree, both files keep what their platform returned.

## Running dynamics

| Field | Value |
| --- | --- |
| Average cadence | 168 steps/min |
| Max cadence | 176 steps/min |
| Average stride length | 90.50 cm |
| Average ground contact time | 268.0 ms |
| Average vertical oscillation | 8.90 cm |
| Ground contact balance | not returned |
| Average power | 290 W |
| Max power | 410 W |
| Normalized power | 296 W |

## Load and effort

| Field | Value |
| --- | --- |
| Aerobic training effect | 2.9 |
| Anaerobic training effect | 0.0 |
| Training effect label | AEROBIC_BASE |
| Training load | 78.0 |
| Body battery impact | -8 |
| Workout feel (Garmin scale 0-100) | 75 |
| Perceived effort (Garmin scale 0-100) | 30 |

Keep only fields the second platform adds or that are needed to match the
session. Write "not returned" for a missing value; never estimate one.

## Notes

(Athlete's corrections and context go here. The numbers above are never
edited.)
