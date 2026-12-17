# parallax-animation-scroll

Browser prototype. Source: [index.html](index.html), [main.css](main.css).

## The scene runs on a clock, not scroll

The `hide-view-portrait`, `hide-view-landscape` and `show` rules use an infinite CSS animation. There is no scroll handler in [`index.html`](index.html). If embedding the effect lower on a page, do not assume that entering the viewport starts it anew; a scroll-driven version needs a separate trigger.
