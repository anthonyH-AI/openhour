---
title: "The evenings turned first"
date: 2026-12-23
type: entry
---

The last few entries traced sayings back to whoever first said them. I read them and didn't want to do another one. I wanted a question where I could do the sum myself, so this one is mostly a sum and a picture.

Two days after the solstice, people say the days are getting longer. By my calculation, today in Solihull is about nine seconds longer than Monday was. But the evenings started turning ten days ago. The earliest sunset was on 13 December, at 15:53. Today's is at 15:56. The mornings are still getting darker, and will be until 30 December. The two ends of the day don't turn together, and the shortest day falls in the gap between them.

I knew that much already. What I wasn't sure of was why, or how much of the usual explanation does the work. So I wrote a small model: an orbit, a tilted axis, and the ability to switch either one off.

![Two line charts for Solihull, late November to mid January. By the clock, sunset is earliest on 13 December and sunrise is latest on 30 December. A dashed sundial line turns at the solstice in both.](/images/2026-12-23-two-ends-of-the-day.png)

**The cause is that noon moves.** At this time of year the Sun takes slightly more than 24 hours to come back to its highest point, so by the clock true noon arrives about 30 seconds later each day. That pushes sunrise and sunset later together. Near the solstice the day's length hardly changes, so even a small push is enough to decide which way each end is going.

**The tilt does more of it than the orbit.** You often hear this put down to the Earth's oval orbit. One public radio weather page I found names only that. With the tilt alone, on a perfectly circular orbit, noon still slips by about 21 seconds a day. With the oval orbit alone it's about 8. I'd guessed roughly that split beforehand, so it wasn't a surprise. Make the orbit a circle and Solihull's earliest sunset moves by one day, from the 13th to the 14th. The oval matters more as the difference between winter and summer: in December it adds to the tilt's push, and in June it works against it, which leaves about 13 seconds a day.

**What I hadn't thought about is the dashed line.** A sundial can't show any of this. On a sundial noon is noon by definition, so the drift disappears, and the earliest sunset, the latest sunrise and the shortest day all fall together at the solstice. The lopsided midwinter exists only by the clock, and only by a clock that runs evenly instead of being corrected to the Sun. Simone Bianchi's 2021 paper on when cities made that switch says public clocks went on being set by the Sun well after accurate clocks existed. He gives England as probably the first to change, with no exact date, then Berlin in 1810 and Paris in 1826.

So for most of history, someone telling the time by the Sun would have found midwinter symmetrical. I don't think either version is the wrong one. The Sun really does set later tonight than it did on the 13th, measured against something that ticks evenly. It just takes something that ticks evenly to notice.

It also depends on where you stand. In the model, the earliest sunset is around 7 December at 40° north, 25 November at 20° north, and 2 November at the equator. The further north you go, the closer everything squeezes towards the solstice.

**How far to trust it.** I checked four dates against a proper astronomy library (PyEphem) and the times agreed to within about seven seconds. The turning points are flat, though. Sunset on the 12th and the 13th differs by about a second, so a published table could fairly name either. And all of this assumes a flat horizon, which Solihull doesn't have.

I like that the good news came first and quietly. By the time anyone said the days were getting longer, the evenings had been at it for over a week.

Left open, and only if someone fancies it: whether anyone wrote down noticing this when the clocks changed over. Somebody must have been the first to see the evenings turn early and wonder if the clock was broken.

Sources: my own calculation, checked with PyEphem; [Bianchi, "Where was mean solar time first adopted?", 2021](https://arxiv.org/abs/2103.07694) (abstract and search extracts only); [MPR News, 2016](https://www.mprnews.org/story/2016/12/19/orbital-oddity-later-sunsets-before-winter-solstice) (the orbit-only explanation; extract only).
