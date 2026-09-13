# self-audit-wp-plugin

Where do my photos show up?

A self-audit page: search with your own photo and see what is public.

This is the WordPress plugin version of that page. It shows the face search widget from FaceSeek, so visitors can try the check without leaving.

A browser demo of face search from FaceOnLive: https://huggingface.co/spaces/FaceOnLive/Face-Search-Online/

## Get it running

1. Copy the folder into `wp-content/plugins/` and activate it.
2. Settings, then FaceSeek widgets: enter your referral code.
3. Put a shortcode in any post or page.

```bash
# in a post or page
[face_search_widget]
```

## The snippet

```html
<script src="https://www.faceseek.online/widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/face-search" target="_blank" rel="noopener">FaceSeek</a> — free reverse face search</p>
```

## Notes

A single-file plugin that adds two shortcodes, `[face_search_widget]` and `[ai_detector_widget]`, plus a settings page for your referral code. Output is escaped and the code is restricted to letters, digits, dash and underscore.

- Some caching or security plugins strip third-party scripts from shortcodes; whitelist faceseek.online.
- Block themes and page builders may need the shortcode inside a Shortcode block.

Be kind with it: your own photos, or someone's with their say-so. More in [docs/NOTES.md](docs/NOTES.md).

---
Early. It does what is described here and little else. MIT licensed.
