# portfolio-assets

Static assets (images, project media, and related files) for [atwell.dev](https://atwell.dev) — Gabriel Atwell’s portfolio.

This repo acts as a lightweight CDN so the main portfolio stays lean and assets can be versioned independently.

**Used by:** [atwell.dev](https://atwell.dev)  
**Main portfolio repo:** [gabeatwell/portfolio](https://github.com/gabeatwell/portfolio)

---

## Features

- Central place for all portfolio images, icons, textures, and project media
- Served via [jsDelivr](https://www.jsdelivr.com/) for fast global delivery
- Versioned with Git tags for stable, cacheable URLs
- Keeps the main SvelteKit portfolio repo focused on code

---

## Usage

### jsDelivr (recommended)

[cdn.jsdelivr.net/gh/gabeatwell/portfolio-assets@assets-1](https://cdn.jsdelivr.net/gh/gabeatwell/portfolio-assets@assets-1/)


**Examples:**

[cdn.jsdelivr.net/gh/gabeatwell/portfolio-assets@assets-1/images/atwellUI_social-media.webp](https://cdn.jsdelivr.net/gh/gabeatwell/portfolio-assets@assets-1/images/atwellUI_social-media.webp)
[cdn.jsdelivr.net/gh/gabeatwell/portfolio-assets@assets-1/images/asphalt-texture.webp](https://cdn.jsdelivr.net/gh/gabeatwell/portfolio-assets@assets-1/images/asphalt-texture.webp)


### Raw GitHub

[raw.githubusercontent.com/gabeatwell/portfolio-assets/main](https://raw.githubusercontent.com/gabeatwell/portfolio-assets/main/)


---

## Structure

```text
portfolio-assets/

├── images/          # Icons, screenshots, textures, social images, UI assets

├── projects/        # Project-specific media

└── README.md
```


---

## Versioning

Assets are currently pinned to the `assets-1` tag for stable CDN URLs.

When you add or change files and want a new immutable version:

1. Commit & push to `main`
2. Create a new tag (e.g. `assets-2`)
3. Update references in the portfolio to the new tag

---

## Notes

- Prefer **WebP** (and AVIF where useful) for images
- Keep file names descriptive and consistent
- Heavy or frequently changing assets live here so the main portfolio repo stays focused on code

---

**Author:** [Gabriel Atwell](https://github.com/gabeatwell)  
**Portfolio:** [atwell.dev](https://atwell.dev)
