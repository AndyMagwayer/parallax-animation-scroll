# parallax-animation-scroll

Open [index.html](index.html) to inspect the browser demo.

## Keep the scene reveal on a shared clock

Both `.old-page` and `.new-page` use `--duration: 2.8s` in [main.css](main.css). The new view stays at 40 percent opacity and zero saturation until 40 percent of the shared cycle, then reaches full opacity and saturation at 80 percent. Change the custom property to slow both views together, rather than adjusting one animation duration independently and desynchronizing the two phases.
