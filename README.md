# parallax-animation-scroll

Open [index.html](index.html) for the standalone CSS demo.

## Keep the three mask positions in matching order

[`main.css`](main.css) defines three masks on `.old-page`: tail, space, and ship. The corresponding comma-separated `mask-size` and keyframe `mask-position` entries apply in that same order. If replacing an individual SVG, update its slot in each orientation's mask and keyframe lists instead of reordering one list alone; otherwise movement may be applied to the wrong artwork.
