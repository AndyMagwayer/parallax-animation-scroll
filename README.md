# parallax-animation-scroll

Open [index.html](index.html) for the standalone CSS demo.

## Verify nested media rules before tuning mask artwork

[main.css](main.css) nests the orientation queries directly inside `.old-page` and includes a nested height query in the landscape branch. These depend on native CSS nesting support. If the old scene stays unmasked and static in a target browser, inspect whether those nested rules were parsed; flatten them into top-level media queries for a compatibility build.
