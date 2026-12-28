# AttiqoLabs public hub

Five static HTML pages and one shared stylesheet. The current GitHub Pages project is at `https://attiqolabs.github.io/attiqo/`. The revised hub points to the checkout and the fictional sample PDF served by the audit product. Publish the matching Pages release first.

## Combined site

From `products/SEO-pipeline`, run `npm run build:site` followed by `npm run verify:site`. This packages an allowlist of hub assets into Pages under `/hub/`. The same origin serves checkout at `/#checkout`, status, policies, sample PDF and the optional aggregate feedback tally. The source here stays usable without a build. Do not copy any API credentials, customer records or private reports into this repository.

Use the combined origin for new links once released. Prefer one indexed hub. Retire duplicate GitHub content with redirects or updated canonicals only after the combined release is verified. Keep the launch price, sample limit and delivery window aligned with the Worker.

## Crawler scope

The project-level `/attiqo/robots.txt` is only a template. Google reads the [host root](https://developers.google.com/crawling/docs/robots-txt/robots-txt-spec). The tested Pages bundle uses its own root robots and sitemap including all five hub pages. If GitHub remains active, merge the sitemap directive from this repository's [robots.txt](robots.txt) into the host owner's root file in `attiqolabs/attiqolabs.github.io`. Preserve rules for other projects. Verify `https://attiqolabs.github.io/robots.txt` responds with HTTP 200 and contains the intended sitemap. This project repository cannot publish that URL.

## Editing Note

Before adding a LinkedIn Company Page, add its URL to `sameAs` in `index.html` and the footer links.
