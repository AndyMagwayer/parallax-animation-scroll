# parallax-animation-scroll

Open [index.html](index.html) for the standalone CSS demo.

## Match mask animation to the preview orientation

In [main.css](main.css), portrait and landscape each select different mask sizes and separate keyframes. The landscape rule also changes the first mask's dimensions when height is at most 300px. A layout may therefore animate differently in a wide, short embed than in a portrait viewport. Compare both orientations and the 300px height breakpoint before treating the difference as a timing bug.
