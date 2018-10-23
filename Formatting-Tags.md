<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Add the imported Instagram data using these custom tags:](#add-the-imported-instagram-data-using-these-custom-tags)
- [Or use these conditional tags:](#or-use-these-conditional-tags)
- [Condtionally add markup based on the Instagram media type.](#condtionally-add-markup-based-on-the-instagram-media-type)
- [The default template used for the imported Post Content is:](#the-default-template-used-for-the-imported-post-content-is)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

You can control the content of the title and content of the imported posts using custom formatting tags (like `**insta-image**`, `**insta-text**`, and others).

### Add the imported Instagram data using these custom tags:

- `**insta-text**` - The Instagram caption
- `**insta-image**` - The Instagram image tag
- `**insta-link**` - The Instagram image source url
- `**insta-embed-image**` - The Instagram image embed for this post (use instead of `**insta-image**`)
- `**insta-embed-video**` - The Instagram video embed for this post
- `**insta-image-link**` - The link to the Instagram post
- `**insta-location**` - The location where the photo was taken.
- `**insta-filter**` - The Instagram filter used.

### Or use these conditional tags:

- `[if-insta-text]Photo Caption: **insta-text**[/if-insta-text]`
- `[if-insta-location]Photo taken at: **insta-location**[/if-insta-location]`

### Condtionally add markup based on the Instagram media type.

- `[if-insta-type-image]<a href="**insta-link**" target="_blank">**insta-image**</a>[/if-insta-type-image]`
- `[if-insta-type-carousel][gallery link="file" size="large"][/if-insta-type-carousel]`
- `[if-insta-type-video]**insta-embed-video**[/if-insta-type-video]`


### The default template used for the imported Post Content is:

```html
[if-insta-type-image]<p><a href="**insta-link**" target="_blank">**insta-image**</a></p>[/if-insta-type-image]
[if-insta-type-carousel][gallery link="file" size="large"][/if-insta-type-carousel]
[if-insta-type-video]**insta-embed-video**[/if-insta-type-video]
<p>Instagram filter used: **insta-filter**</p>
[if-insta-location]<p>Photo taken at: **insta-location**</p>[/if-insta-location]
<p><a href="**insta-link**" target="_blank">View in Instagram &rArr;</a></p>
```
