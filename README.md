# WebSite-Header

## Test the background crop at different widths

This prototype is one empty `.container` in [index.html](index.html). Its full-viewport sizing and background are in [style.css](style.css); it has no navigation or header text yet.

Once the background is rendering, compare a wide desktop viewport with a tall phone viewport. `background-size: cover` fills the container without letterboxing, which crops the image when its aspect ratio differs from the viewport. `background-position: center` keeps the center visible. For an off-center subject, adjust the position rather than stretching the image.
