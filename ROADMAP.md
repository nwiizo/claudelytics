# Make a cost report's time window unambiguous

Before comparing spend, an operator needs to know that a report covers
the requested dates. A preset could silently win over an explicit range.

## v0.7.0

Reject conflicting date selectors before reading session logs. A range
such as `--since 20260101 --until 20260131` remains valid. Test two
overlapping presets and a preset mixed with an explicit boundary.

## Next

Include the resolved timezone and period in exported report metadata.
Compare the same synthetic session around local midnight in two zones.
Keep existing total fields stable and distinguish missing prices from zero cost.
