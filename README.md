# AttiqoLabs public hub

The primary company homepage is [attiqolabs.github.io/attiqo/](https://attiqolabs.github.io/attiqo/). Edit `index.html` and `styles.css` in this repository. The site is static and keeps the existing project subpath. The audit product hosts its own checkout and fictional sample PDF.

## Add a product

Copy a `product-line` article inside `#products`. Add the name, the job it helps with, its availability, an original icon and a working detail link. Keep the current audit checkout link in `.hero-actions` for the combined build. Confirm an offer is live before adding a purchase button. Update `llms.txt`, and add any new public HTML page to `sitemap.xml`. Use relative paths for this site’s pages and assets.

The illustration switcher and mobile menu use inline JavaScript. With scripting off the homepage shows a static drawing and open navigation. Keep the `#coverage` section for the optional Cloudflare feedback tally.

## Combined site

From `products/SEO-pipeline`, run `npm run build:site` followed by `npm run verify:site`. This packages an allowlist of hub assets into Pages under `/hub/`. The same origin serves checkout at `/#checkout`, status, policies, sample PDF and the optional aggregate feedback tally. The source here stays usable without a build. Do not copy any API credentials, customer records or private reports into this repository.

GitHub Pages is the primary company home. The Cloudflare copy is a separate release. Rebuilding or publishing this project does not update the copy. Keep the launch price, sample limit and delivery window aligned with the Worker.

## Crawler scope

The project-level `/attiqo/robots.txt` is only a template. Google reads the [host root](https://developers.google.com/crawling/docs/robots-txt/robots-txt-spec). The tested Pages bundle uses its own root robots and sitemap including all five hub pages. If GitHub remains active, merge the sitemap directive from this repository's [robots.txt](robots.txt) into the host owner's root file in `attiqolabs/attiqolabs.github.io`. Preserve rules for other projects. Verify `https://attiqolabs.github.io/robots.txt` responds with HTTP 200 and contains the intended sitemap. This project repository cannot publish that URL.

## Editing Note

Before adding a LinkedIn Company Page, add its URL to `sameAs` in `index.html` and the footer links.
