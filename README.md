# [Willekleur](https://willekleur.nl/)

Internet artwork that changes color randomly.

![Screenshot.](https://netplasticism.com/images/screenshot-1024x768-333.jpg)

## Implementation

The artwork starts at black and continuously interpolates between independently selected RGB colors using the original swing easing (a cosine curve) and random transition durations from 500 to 10,500 ms. Each channel now includes its full 0–255 range. No jQuery, jQuery UI or analytics are required. Click/tap or press Enter/Space to pause or resume the current transition. Hidden tabs suspend animation, and visitors who prefer reduced motion start with a static random color. The PHP-generated icons and preview retain their original random color behavior and dimensions.
