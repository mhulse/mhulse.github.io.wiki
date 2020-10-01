## a11yresources

- [a11yresources: A growing list of accessibility tools and resources](https://a11yresources.webflow.io/)

## Text spacing bookmarklet

> Users must be able to adjust text spacing with no loss of content or functionality.

- [text spacing bookmarklet](https://www.html5accessibility.com/tests/tsbookmarklet.html)

## Colour Contrast Analyser

> The Colour Contrast Analyser (CCA) helps you determine the legibility of text and the contrast of visual elements, such as graphical controls and visual indicators.

- [Marketing page](https://developer.paciellogroup.com/resources/contrastanalyser/)

## Web Developer browser extension

- [Chrome Web Store: Extensions > Web Developer](https://chrome.google.com/webstore/detail/web-developer/bfbameneiokkgbdmiekhjnmfkcnldhhm)

Useful functions:

1. <kbd>Outline</kbd> > <kbd>Outline Tables</kbd> (e.g. differentiate between “layout” and “data” tables)
1. <kbd>Miscellaneous</kbd> > <kbd>Linearize page</kbd> (e.g. show page in DOM order to verify layout tables still have the correct reading order)

## Nu Html Checker

- [Nu Html Checker Form](https://validator.w3.org/nu/)
- [About the Nu Html Checker](https://validator.w3.org/nu/about.html)

Add the two bookmarklets to your browser bookmarks:

- Check serialized DOM of current page
- Check for WCAG 2.0 parsing compliance

Run the first bookmarklet in the browser tab containing your target page. It will send the page’s DOM to the checker and show the results in a new browser tab.

Run the second bookmarklet in the browser tab containing the checker results. It will filter the results to show only WCAG parsing errors.

Examine the filtered results to verify that there are no errors related to:

- Missing start or end tags
- Duplicate attributes
- Improper nesting of elements

## axe

> axe: Accessibility for Development Teams

- [Marketing page](https://www.deque.com/axe/)
- [Chrome installation page](https://chrome.google.com/webstore/detail/axe-web-accessibility-tes/lhdoppojpmngadmnindnejefpokejbdd?hl=en-US)

To start testing for accessibility, open the browser’s Developer Tools, navigate to the aXe tab, and run an analysis on a webpage.

## Accessibility Insights for Web

> Accessibility Insights for Web helps developers quickly find and fix accessibility issues. Learn more about Accessibility Insights at <https://aka.ms/accessibilityinsights>

- [Homepage](https://accessibilityinsights.io/)
- [Chrome installation page](https://chrome.google.com/webstore/detail/accessibility-insights-fo/pbjjkligggfmakdaogkfomddhfmpjeni?hl=en)

The default keyboard shortcut to launch Accessibility Insights for Web is <kbd>CMD</kbd> + <kbd>SHIFT</kbd> + <kbd>K</kbd>.

## Chrome Audits

> The Audits panel is now powered by [Lighthouse](https://developers.google.com/web/tools/lighthouse). Lighthouse provides a comprehensive set of tests for measuring the quality of your web pages.

- [DevTools Release Notes (Chrome 60 )](https://developers.google.com/web/updates/2017/05/devtools-release-notes#lighthouse)
- [Lighthouse](https://github.com/GoogleChrome/lighthouse)

**Run it:** Open Chrome DevTools, select the Audits panel, and hit "Run audits".

## macOS VoiceOver

> Every Mac is built with assistive technologies to support people who are blind or have low vision. The VoiceOver screen reader describes exactly what’s happening on your screen. Hover Text lets you instantly magnify a selection of text. And Display Accommodations support color blindness and other vision needs.

- [Homepage](https://www.apple.com/accessibility/mac/vision/)
- [WebAIM: Using VoiceOver to Evaluate Web Accessibility](https://webaim.org/articles/voiceover/)

VoiceOver works best with Safari. If you try to use it with any other browser, it may work for some things, but not as consistently as with Safari.

You must enable full keyboard accessibility before testing with Safari:

1. Open Safari Preferences.
1. Select Advanced.
1. In “Accessibility:”, check the box next to “Press Tab to highlight each item on a webpage”.

Keyboard accessibility is NOT enabled by default on a Mac! Your accessibility and screen reader test results will be inaccurate if you do not enable keyboard accessibility in the following two places:

1. **System Settings:** <kbd>Keyboard</kbd> > <kbd>Shortcuts</kbd> > <kbd>Full Keyboard Access</kbd> > <kbd>All controls</kbd>
1. **Safari Settings:** <kbd>Advanced</kbd> > <kbd>Accessibility</kbd> > “Press Tab to highlight each item on a webpage”

Once the above steps are complete, open a webpage in Safari and enable the VoiceOver utility using the <kbd>F5</kbd> key (if on laptop, you may need to hold <kbd>fn</kbd> + <kbd>command</kbd> + <kbd>F5</kbd>).

The VoiceOver Activation keys (called **VO** keys) are <kbd>control</kbd> + <kbd>option</kbd>. These keys are used to access special VoiceOver commands and functions.

Use the **VO** keys and the arrow keys to navigate the page.

**See:** [VoiceOver User Guide](https://help.apple.com/voiceover/mac/)

Disable the VoiceOver utility using the <kbd>F5</kbd> key.

## Links

- [Accessibility Tips for Web Developers](https://dev.to/addyosmani/accessibility-tips-for-web-developers-4cn0)