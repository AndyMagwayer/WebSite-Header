# WebSite-Header

Browser prototype. Source: [index.html](index.html), [style.css](style.css).

## Diagnose a missing background

`.header` declares the gradient and image in one `background-image` property in [`style.css`](style.css). The two `rgba(...)` color stops are missing a separating comma, which can invalidate the entire declaration, including the image layer. If the hero looks blank, check the computed `background-image` value before assuming the asset request failed.
