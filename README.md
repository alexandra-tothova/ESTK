# ESTK Technik — GitHub Pages website

## Publish once

1. Extract this ZIP and put the **contents** of `ESTK-Website` at the root of your GitHub repository, not inside another folder. Include the hidden `.github` folder. The repository root must contain `index.html`, `photos`, `documents`, `update-gallery.py`, and `.github`.
2. Use `main` or `master` as the publishing branch. For another branch, change `branches` in `.github/workflows/deploy.yml`.

3. In the repository, go to **Settings → Pages → Build and deployment → Source** and choose **GitHub Actions**.
5. Commit/push the files. If the initial run happened before Pages was enabled, go to **Actions → Build and deploy website → Run workflow**.
6. Wait for the workflow to finish. Your website URL is shown under Settings → Pages and in the deployment.

GitHub Actions must be enabled for the repository. Availability of Pages for private repositories depends on your GitHub plan. No GitHub connection or deployment has been made by this package.

## Add or remove photos

- Upload/commit new images directly into `photos/` on the publishing branch. JPG, JPEG, PNG, WebP, GIF, and AVIF are supported (case-insensitive extensions). Subfolders are not scanned; SVG is intentionally excluded.
- The workflow generates the gallery list and publishes the site. New photos appear after a successful deployment and page refresh; this is not live filesystem watching.
- Delete and commit a photo to remove it from the gallery. You may remove its optional captions entry too.
- New photos get a translated generic caption. For a descriptive caption, edit `photos/captions.json` using the exact filename, including its extension:

```json
"new-installation.jpg": {
  "de": "Kabelinstallation",
  "sk": "Káblová inštalácia",
  "en": "Cable installation"
}
```

Add this inside the existing JSON object, using a comma between entries and no trailing comma. Existing caption entries determine the initial gallery order; photos without entries follow alphabetically. Photos are not automatically compressed: resize large uploads first (approximately 1600–2000 pixels on the long edge is usually sufficient).

`photos/gallery.js` is generated during deployment. It need not be edited or committed after adding photos. The included copy allows an immediate local preview of the six original photos. For a local preview of later additions, run `python update-gallery.py` (or `python3 update-gallery.py`), then open `index.html`.

## Booklet downloads

The download button follows the selected page language:

- German → `documents/ESTK-Technik-Booklet-DE.pdf`
- Slovak → `documents/ESTK-Technik-Booklet-SK.pdf`
- English → `documents/ESTK-Technik-Booklet-EN.pdf`

All three included PDFs are the updated versions with installation photos. To update one, replace the PDF while keeping its filename. Relative links work both at a GitHub Pages root URL and under a repository subpath.

## Package layout

```
index.html
photos/
  captions.json
  gallery.js
  ...image files...
documents/
  ESTK-Technik-Booklet-DE.pdf
  ESTK-Technik-Booklet-SK.pdf
  ESTK-Technik-Booklet-EN.pdf
update-gallery.py
.github/
  workflows/
    deploy.yml
README.md
```

The logo and favicon remain embedded in the HTML. Gallery images and downloadable booklets are separate files. Existing company text, forms, legal content, and language switching are retained.
