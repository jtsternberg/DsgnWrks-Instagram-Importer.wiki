You can control the content of the title and content of the imported posts using custom formatting tags (like `**insta-image**`, `**insta-text**`, and others).


Add the imported Instagram data using these custom tags:

- `**insta-text**` - The Instagram caption
- `**insta-image**` - The Instagram image tag
- `**insta-link**` - The Instagram image source url
- `**insta-embed-image**` - The Instagram image embed for this post (use instead of `**insta-image**`)
- `**insta-embed-video**` - The Instagram video embed for this post
- `**insta-image-link**` - The link to the Instagram post
- `**insta-location**` - The location where the photo was taken.
- `**insta-filter**` - The Instagram filter used.

Or use these conditional tags:

- `[if-insta-text]Photo Caption: **insta-text**[/if-insta-text]`
- `[if-insta-location]Photo taken at: **insta-location**[/if-insta-location]`


The default template used for the imported Post Content is:

```html
<p><a href="**insta-link**" target="_blank">**insta-image**</a></p>
<p>Instagram filter used: **insta-filter**</p>
[if-insta-location]<p>Photo taken at: **insta-location**</p>[/if-insta-location]
<p><a href="**insta-link**" target="_blank">View in Instagram &rArr;</a></p>
```
