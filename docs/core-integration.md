# How VCTRbase shows these screenshots

The app reads [`screenshots/index.json`](../screenshots/index.json) from this repo's `main` branch
and shows the images on the marketplace cards and on each plugin's page.

- **Lookup.** By plugin slug, without a leading `vb-`: `vb-gratitude` uses the `gratitude` entry.
- **A plugin's own list wins.** On the page of an installed plugin, a `screenshots` array in its
  manifest is used instead.
- **Delay.** The app caches the index, so a merged change does not show at once.
- **No entry, no image.** The plugin shows a "No preview" tile.

To add or replace an image, see [screenshots.md](screenshots.md).
