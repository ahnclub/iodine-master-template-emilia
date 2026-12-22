# Iodine Master Template – Emilia version

> **Building something new? Follow the brand guide: [docs/BRAND-GUIDE.md](docs/BRAND-GUIDE.md).** It covers all new pages, product templates, emails and swipe cards. Existing pages don't change unless the brand owner asks.
>
> **Logo:** Always use the real logo image. Never type the brand name in place of the logo. On new pages, use `docs/logo/logo_ink.png` on light backgrounds and `docs/logo/logo_bone.png` on navy (copy them into the new page's own image folder). The logo files in `img/` are the old logo, used by the existing page. Leave them as they are.
>
> **Photos, for now (Dec 21, 2026):** Only use photos from the approved set. Use a placeholder for anything else. Don't generate new AI product photos or use stock product photos. See the [approved list](docs/BRAND-GUIDE.md#approved-photos-by-product).

**What this is:** a standalone copy of the Perfect Iodine product page.

**Where it came from:** it's a copy of `/k` from the `ahnclub/perfect-iodine-previews` repo, taken on Dec 21, 2026 after the white space fix. That copy includes the full-width Key Benefits section, the frosted glass and the home-page colors. From here on, this repo is its own copy: changes here don't affect /k, and changes to /k don't come here.

**How to open it:** open `index.html` in any browser. It works offline, straight from the folder, with nothing to install. The only links that need the internet are the "Get the Kit" links to the store at activationproducts.com.

## Where to make edits

- `index.html` holds the whole page in one file: the text, the layout and styling (CSS), and the small scripts (photo gallery, bundle picker, sticky buy bar, FAQ).
- `img/` holds the photos, the designed gallery cards and the "As featured in" logos (in `img/press/`). If you swap a photo, keep the file name or update it in `index.html`.
- `assets/` holds the fonts: Newsreader, Inter Tight and JetBrains Mono, loaded by `assets/fonts/fonts.css`.

All paths are relative, so the folder works anywhere.
