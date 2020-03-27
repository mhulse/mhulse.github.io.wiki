## Marking image as decorative

Use an empty `alt` attribute:

```html
<img src="foo.jpg" alt="">
```

> In theory `aria-hidden="true"` should work, but it would require the consuming technology to understand `aria`. An empty `alt` attribute is the standard for assistive technologies (like screen readers) denoting that the image should be ignored.