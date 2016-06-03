Keyboard Accessible Anchors
---------------------------

Adding `tabIndex` in order to avoid `href="#"` like so:

```html
<a tabindex="0" onclick="…">Some interesting link</a>
```

to anchors will mean that the anchor is no longer activatable with enter, unless you add a key event listener.

It's easier just to keep the `href="#"` and do `event.preventDefault()` in your click handler:

```html
<a href="#" onclick="event.preventDefault()…">Some interesting link</a>
```