# RemoteVM Official — Brand & Ecosystem Portal

Official GitHub Pages site for [about.remotevm.ir](https://about.remotevm.ir/).

## Structure

- `index.html`: Persian RTL brand and product portal.
- `assets/css/main.css`: responsive design system and page styles.
- `assets/js/main.js`: accessible mobile navigation and current-year footer.
- `docs/index.html`: Live.RemoteVM usage guide.
- `404.html`: branded not-found page.
- `robots.txt` / `sitemap.xml`: basic crawl directives and sitemap.

## Deployment

The repository is configured for GitHub Pages with the custom domain in `CNAME`. The `Gpt-design` branch is an implementation branch; review it before changing the production Pages source or merging to `main`.

## Validation

Run the checks in `.github/workflows/pages-check.yml` on every push and pull request. The site uses static HTML/CSS/JS and does not require a build step.

## Content policy

Product descriptions intentionally avoid unverified performance guarantees. Confirm current product behavior before adding claims about resolution, latency, global CDN coverage, encryption guarantees, or availability.
