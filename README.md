# WebSite-Header

## Keep future header content readable when artwork is unavailable

[style.css](style.css) assigns only `background-image` to the empty full-screen `.container`, with no explicit `background-color` or foreground text color. If adding a headline, choose a contrasting fallback color pair so the heading remains readable when the gradient or image is unavailable. Disable the background image in DevTools to check that the text and controls still read clearly. The current markup contains no headline.
