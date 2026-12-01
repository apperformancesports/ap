# AP. Performance Sports — website starter

This is a static, responsive rebuild based on the publicly visible content and structure of the current Wix site:
https://apperformancesport.wixsite.com/my-site-1

## Files
- `index.html` — page content and structure
- `styles.css` — responsive styling
- `script.js` — mobile navigation and current year

## Preview locally
Open `index.html` in a browser. No build step or package installation is required.

## Publish with GitHub + Cloudflare Pages
1. Create a new GitHub repository (for example, `ap-performance-website`).
2. Upload `index.html`, `styles.css`, and `script.js` to the repository root.
3. In Cloudflare, open **Workers & Pages** and create a Pages project connected to that GitHub repository.
4. Choose **Direct Upload / static assets** only if using the direct upload flow. For a Git-connected Pages project, select the static HTML option / no framework.
5. Set the build command to blank and the output directory to `/` (repository root).
6. Deploy and test the `*.pages.dev` preview URL.
7. Only after testing, connect your custom domain in Cloudflare Pages and verify DNS.

## Before replacing Wix
- Confirm the custom domain you want to use.
- Check whether you use domain email, Wix bookings, payments, member accounts, or other Wix apps.
- Replace or recreate those features before changing DNS.
- The existing Typeform athlete intake link is retained in the calls to action.

## Notes
This is a front-end starter recreation, not an export of Wix's proprietary source code. The original Wix site's image assets and any hidden pages, interactions, CMS content, SEO settings, analytics, and integrations are not included. The hero uses a CSS-created graphic treatment rather than copying an unavailable original image. Update copy, imagery, links, and brand details before launch.
