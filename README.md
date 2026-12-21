# Chaddies on Regent

Website for Chaddies on Regent, New Lambton NSW. Plain HTML, no build step.

## Files
- `index.html`: the whole site (pages switch with #links, e.g. `/#contact`)
- `images/`: photos and logo
- `robots.txt`, `sitemap.xml`: help Google find the site at https://chaddies.com.au/

## Before going live, check
- Menu prices (they are placeholders)
- Opening hours and phone numbers

## Publishing on Cloudflare Pages
Workers & Pages → Create → Pages → Connect to Git → pick this repo →
Framework preset: None, build command: blank, output directory: `/`.
Then Custom domains → add `chaddies.com.au` (and `www.chaddies.com.au`).
