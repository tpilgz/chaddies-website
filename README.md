# Chaddies on Regent

Website for Chaddies on Regent, New Lambton NSW. Plain HTML, no build step.

## Files
- `index.html`: the whole site (pages switch with #links, e.g. `/#contact`)
- `images/`: photos and logo
- `robots.txt`, `sitemap.xml`: help Google find the site at https://www.chaddies.com.au/

## Before going live, check
- Menu prices (they are placeholders)
- Opening hours and phone numbers

## Publishing on Cloudflare Pages
This repo is already linked to the Cloudflare Pages project `chaddies-website`.
- Every branch gets a preview address on `chaddies-website.pages.dev`.
- Merging into `main` publishes to `chaddies-website.pages.dev`, and to the custom domain once one is added.
- To add the domain: Cloudflare → Workers & Pages → `chaddies-website` → Custom domains → add `www.chaddies.com.au`.
