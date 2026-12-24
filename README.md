# WebSite-Header

## Check viewport height on mobile browsers

The empty `.container` in [style.css](style.css) is sized to `100vh`. A mobile browser's dynamic address bar can change the visible area without matching that height. When adding foreground header content, compare the screen with the browser toolbar expanded and collapsed; consider a dynamic or small viewport unit depending on whether content must track the visible height or remain stable.
