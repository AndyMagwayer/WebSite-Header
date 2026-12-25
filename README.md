# WebSite-Header

## Supply the font resource before adding a heading

The reset in [style.css](style.css) sets `font-family: 'Roboto'`, but [index.html](index.html) does not load a web font. This is not a visible issue while the container is empty. When adding header text, provide a local or authorized web font and a sensible fallback stack; inspect the rendered font with the resource unavailable to preserve readable typography.
