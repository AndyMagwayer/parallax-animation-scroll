# Masked transition demo

Open [index.html](index.html) for the standalone browser demo. Styles: [main.css](main.css).

## Keep the fullscreen scene inside the viewport

Both `.old-page` and `.new-page` are absolutely positioned with `inset: 0` relative to the body, which is `100vw` by `100vh` and has no margin reset. Browser default body margins can offset the supposedly edge-to-edge layers, and `overflow: hidden` can hide the resulting edge. Check computed body margins when an unexplained outer strip appears instead of resizing the masks.
