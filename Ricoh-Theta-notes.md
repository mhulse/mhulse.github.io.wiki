## Sharing

### Q: Can one upload pano to Theta's site without using Facebook?

**A:** No. Looks like you have to login to [theta360.com](https://theta360.com) using Facebook.

### Q: How to upload to Microsoft [Photosynth](http://photosynth.net)?

**A:** Looks like it is only possible to upload via the Photosynth app (it connects to the Theta). Even if you could upload to Photosynth, the embeddable player uses Microsoft Silverlight, so it's not mobile phone friendly.

### Q: Can I embed Ricoh's panoramas?

**A:** Yes. Every panorama player has an option to obtain embed code. Here's an example of that code:

```html
<blockquote data-width="500" data-height="375" class="ricoh-theta-spherical-image" >Intelligent Drive Simulator #theta360 - <a href="https://theta360.com/s/Aet" target="_blank">Spherical Image - RICOH THETA</a></blockquote>
<script async src="https://theta360.com/widgets.js" charset="utf-8"></script>
```

Looks like it uses Flash for those that support it and HTML5 for mobile devices that don't like Flash.