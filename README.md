# SourceFix site (usesourcefix.com)

Static site served by GitHub Pages from `main` at the repo root
(custom domain `usesourcefix.com` via the `CNAME` file). Pushing to
`main` publishes; there is no build step.

Pages: `index.html` (home, pricing, download), `privacy-policy.html`,
and `blog/` (index plus posts). Plugin release zips and the walkthrough
video are also served from this repo.

## SEO / discoverability

- `robots.txt` allows all crawlers and names the sitemap.
- `sitemap.xml` lists the canonical `https://usesourcefix.com/` URLs
  (home, privacy policy, blog index and posts). Add new public pages
  here and bump `lastmod` when a page changes. Submit
  `https://usesourcefix.com/sitemap.xml` in Google Search Console.
- `llms.txt` summarises the product, pricing and blog for AI crawlers.
- Every public page carries a canonical link plus Open Graph tags
  (`og:image` is `https://usesourcefix.com/demo-poster.png`).
- IndexNow: the key file is served at
  `https://usesourcefix.com/46bf05bec435361c80aff66047484989.txt`
  (the key is public by design). After publishing or changing public
  pages, POST the changed URLs to `https://api.indexnow.org/indexnow`
  with `host: "usesourcefix.com"`, the key, `keyLocation` set to that
  key-file URL, and `urlList`.
