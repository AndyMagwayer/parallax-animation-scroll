# parallax-animation-scroll

Open [index.html](index.html) for the standalone browser demo.

## Choose a still frame for reduced-motion mode

[main.css](main.css) runs both scene animations infinitely. The old scene masks animate away while the new scene moves from 40% opacity and zero saturation to its final full-color state. A reduced-motion variant needs to stop both animations AND explicitly select a still state: hide the old layer and make the new layer fully opaque and saturated. Disabling only the keyframes can leave the original overlapping scene visible.

Source-level review; browser behavior not tested.
