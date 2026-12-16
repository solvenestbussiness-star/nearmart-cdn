# NearMart CDN

All images used by the NearMart app, served from a fast global CDN.

| What | Folder | Example |
| --- | --- | --- |
| Product photos (full + `-sm` thumbnail) | `products/` | `products/basmati-rice-1kg.webp` |
| Shop cover photos per shop type | `shops/` | `shops/grocery.webp` |
| Christmas theme artwork | `seasonal/christmas/` | `seasonal/christmas/tree.webp` |
| App icons and favicons | `icons/` | `icons/icon-512.png` |
| Logo, Android icon layers, splash screens | `brand/` | `brand/splash.png` |
| Images used by the admin/owner panel | `panel/` | `panel/products/milk-500ml.webp` |

## How to use an image

Put the file path after the base URL:

```
https://cdn.jsdelivr.net/gh/solvenestbussiness-star/nearmart-cdn@main/<path>
```

For example `https://cdn.jsdelivr.net/gh/solvenestbussiness-star/nearmart-cdn@main/products/milk-500ml.webp`.

- `index.json` lists every file with its full URL and size, for scripts and the database seed.
- `index.html` is a visual gallery of every image.
- The NearMart database (`nearmart-database` repo) already points product `image_url` and shop `cover_url` at these URLs.

## Adding or replacing an image

1. Add the file in the right folder. Use lowercase names with dashes, e.g. `toor-dal-1kg.webp`, and prefer WebP.
2. For product photos, also add a small `-sm.webp` version (about 360 px wide) for phones.
3. Commit to `main`. jsDelivr caches `@main` for up to 12 hours; to refresh a file straight away, open
   `https://purge.jsdelivr.net/gh/solvenestbussiness-star/nearmart-cdn@main/<path>`.
   For files that must never change, link a fixed commit instead of `@main`.

## Photo credits

Some product photos come from the Open Food Facts family of open databases (CC BY-SA 3.0, by their contributors).
