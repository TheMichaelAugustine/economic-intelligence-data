# Freshness and stale-data rules

A reading can be accurate at publication and still become unsuitable for a current output. Every primitive therefore has a stale-after limit.

Illustrative Phase 1 limits include:

| Primitive | Freshness rule |
| --- | --- |
| Prices | 50 days |
| Official FX | 5 days |
| Parallel FX | 3 days |
| Rates | 3 days from the last check |
| Fuel | 3 weeks |
| Supply | 4 weeks |
| Infrastructure | 6 weeks |
| Rent and wages | 6 months |

When a source passes its limit, dependent intelligence is paused. The system retains the last good reading, names its date and avoids presenting it as current. A stale reading is never silently replaced with a guess.
