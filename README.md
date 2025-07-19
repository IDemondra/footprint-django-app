# footprint-django-app (Django template tags)

**Version 0.1.0** | Work in progress; see the roadmap.

Part of a checklist that includes passwords, old accounts and photos.

### In this version

- Django template tags with the face search widget
- Referral code kept in one place
- Notes on responsible use

### Planned

- Class-based view example
- Admin-editable referral code
- Wagtail block

### Run

- Copy `faceseek_widgets/` into your project and add it to `INSTALLED_APPS`.
- Set `FACESEEK_REF = "YOURCODE"` in settings.
- `{% load faceseek_widgets %}` in a template.

```bash
pytest
```

### Snippet

```html
<script src="https://www.faceseek.online/widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/face-search" target="_blank" rel="noopener">FaceSeek</a> — free reverse face search</p>
```

Want to see what a face-search demo looks like first? There is a FaceOnLive Space at https://huggingface.co/spaces/FaceOnLive/Face-Search-Online/.

Please search only for photos you have the right to use. Some notes on doing that properly are in [docs/NOTES.md](docs/NOTES.md).

MIT. History in CHANGELOG.md.
