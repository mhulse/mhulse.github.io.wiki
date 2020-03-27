## Marking image as decorative

Use an empty `alt` attribute:

```html
<img src="foo.jpg" alt="">
```

> In theory `aria-hidden="true"` would work, but that requires the technology to understand `aria`. Empty `alt` are the standard for assistive technologies, like screen readers, denoting that the image should be ignored.