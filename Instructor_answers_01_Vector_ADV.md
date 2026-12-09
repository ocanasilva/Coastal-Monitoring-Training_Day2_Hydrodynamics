## Instructor answer sheet: Notebook 1 (Vector ADV)

### Exercise 1. 15-minute vs 1-hour averages

<img src="images/answers/ADV_ex1_15min_vs_1h.png" width="800">

| | 15-minute averages | 1-hour averages |
|---|---|---|
| Number of values | 228 | 58 |
| Highest mean speed | 0.154 m/s | 0.132 m/s |
| Highest maximum speed | 1.27 m/s | 1.27 m/s |

**How the plot changes:** the lines are smoother and the peaks of the mean speed are lower.

**What you lose:**
- **Short events.** The speed peaks last only an hour or two around each change of tide. Hourly averaging smooths them out and shifts their timing.
- **Detail on how the flow follows the tide.** With only about six points per tidal rise, it is harder to see when the flow starts and stops.
- **The maximum line does not change**, because the maximum of an hour includes the maximum of every 15 minutes in it. This shows that the maxima come from single 4 Hz values, which are the most affected by noise.

### Exercise 2. Wave energy at high and low tide

<img src="images/answers/ADV_ex2_high_vs_low_tide.png" width="800">

| | Infragravity Hm0 (20–300 s) | Gravity-wave Hm0 (3–20 s) |
|---|---|---|
| High tide (depth > 1.8 m, 47 bursts) | ~0.05 m | ~0.08 m |
| Low tide (depth < 1.0 m, 107 bursts) | ~0.004 m | ~0.005 m |

*Wave heights estimated from the area under each spectrum, without the depth correction taught in Notebook 3, so treat them as approximate.*

**Answer:** at low tide there is almost no wave energy. When the tide drops below the reef crest, the reef blocks the waves and the lagoon is ponded, so almost nothing reaches the Gutter. At high tide, water covers the reef crest and both gravity and infragravity waves reach the channel. This is the tidal "filtering" of wave energy described in the paper.

**Point to discuss:** the infragravity band has the tallest peak, but the gravity band carries more energy at high tide, because it covers a much wider range of frequencies. Energy is the **area under the curve**, not the height of the peak.

### Exercise 3. Current rose at high tide only

<img src="images/answers/ADV_ex3_rose_high_tide.png" width="800">

| | All tides | High tide only (depth > 1.8 m) |
|---|---|---|
| Number of 15-min records | 228 | 47 |
| Flow towards SE (90–180°) | 56 % | 45 % |
| Flow towards NW (270–360°) | 33 % | 23 % |
| Flow in other directions | 11 % | 32 % |

**Answer:** yes, the direction changes. At high tide the flow is more spread out and the main petal turns slightly to about 150–165°. When water covers the reef around the channel, the flow is no longer confined to the channel and can cross it at an angle. At low tide, the water can only move along the channel.

**Point to discuss:** the high-tide rose is based on only 47 records. A rose made from little data can look very different from one made from a long record, so always report how many records a rose is based on.

**Extra observation:** the mean x-velocity is +0.025 m/s (towards SE) on the rising tide and −0.008 m/s (towards NW) on the falling tide. In the Gutter, the strongest flows towards the southeast come with the rising tide.
