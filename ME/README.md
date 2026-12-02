# Precious Asogwa Portfolio

A lightweight static portfolio built with HTML, CSS and JavaScript.

## Project files

- `index.html` — portfolio content, metadata and Person structured data
- `styles.css` — responsive bright professional theme, optional dark theme and polished card interactions
- `script.js` — navigation, theme toggle, reveal effects and WhatsApp contact form
- `cv.html` — editable, print-ready CV source
- `Precious_Asogwa_Frontend_Developer_CV.pdf` — downloadable CV
- `Precious_Asogwa_Updated_Software_Engineering_CV.original.pdf` — unchanged backup of the supplied CV
- `robots.txt` and `sitemap.xml` — crawler guidance and canonical sitemap
- `favicon.svg`, `og-image.svg` and `og-image.png` — site icon and social preview artwork
- `trusthub-africa-project.png` and `ecocycle-pay-project.jpg` — supplied project logos
- `engicalc-pro-logo.svg` and `advanced-image-gallery-logo.svg` — original vector project logos
- `*-preview.svg` — original illustrative interface mockups, labeled as mockups rather than screenshots
- `sdg-climate-education-project.jpg`, `aquawatch-project.jpg` and `waste-to-watts-project.jpg` — existing project artwork shown in project cards

## Local preview

Run a local server from this folder:

```powershell
python -m http.server 8000
```

Then open <http://localhost:8000>.

## Google Search Console setup

1. Deploy the contents of this folder to the web root for `https://asogwa.page.gd/` and confirm that the HTTPS site is publicly reachable.
2. In [Google Search Console](https://search.google.com/search-console), add a **URL-prefix** property for `https://asogwa.page.gd/`.
3. Choose an ownership verification method. For the HTML-tag method, add Google's supplied verification meta tag to the `<head>` of `index.html`, deploy it, and select **Verify**. Alternatively, upload Google's verification HTML file to the deployed site root. Keep the token/file supplied by Google unchanged.
4. In the verified property, open **Sitemaps**, submit `https://asogwa.page.gd/sitemap.xml`, and check the reported status.
5. Use **URL Inspection** for `https://asogwa.page.gd/` to request a crawl and review Google's live test. Check the property again later for crawl and indexing reports.

`robots.txt` allows crawling and points to the sitemap. Search Console submission does not guarantee indexing or rankings; Google decides whether and when to index pages.
