# Ishaan Roshan — Personal Website

A fast, SEO-ready personal website with `Person` JSON-LD structured data so search engines associate your name with your profiles.

## Before Deploying
1. Open `index.html` and update:
   - Your bio/tagline
   - Your real LinkedIn, GitHub, X, and email links (both in `<div class="links">` and in the JSON-LD `sameAs` array)
   - Your actual domain URL in `index.html`, `robots.txt`, and `sitemap.xml`

## Free Deployment Options
- **Cloudflare Pages:** Go to Cloudflare Dashboard → Workers & Pages → Create → Pages → Upload assets, and upload this folder.
- **GitHub Pages:** Push this folder to a GitHub repo named `<username>.github.io` and enable Pages in Settings.
- **Netlify / Vercel:** Drag and drop this folder into Netlify Drop or import via Vercel.

## Get Indexed on Google
1. Go to [Google Search Console](https://search.google.com/search-console).
2. Add your deployed URL/domain and verify ownership.
3. Submit `sitemap.xml` and click **Request Indexing** for your homepage.
