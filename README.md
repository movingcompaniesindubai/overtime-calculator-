# Overtime Calculator – Landing Page

A premium, animated single-page website that explains overtime pay and includes a working overtime calculator. It is built with plain HTML, CSS, and JavaScript, so it needs no build step, frameworks, or external images.

## Target Keyword
- Primary: **overtime calculator**

## Files
| File | Purpose |
|------|---------|
| `index.html` | Main page with design, calculator, and 1000+ word SEO article |
| `robots.txt` | Tells search engines which pages they may crawl and points to the sitemap |
| `sitemap.xml` | Lists the page URL for search engines |
| `README.md` | Project documentation |

## Features
- Luxury navy and gold theme with animated gradient heading and floating background orbs
- Scroll-reveal animations (disabled automatically for users who prefer reduced motion)
- Working overtime calculator (regular hours, overtime hours, overtime rate, overtime pay, total gross pay)
- Inline SVG illustrations that load instantly and need no external image hosting
- Semantic HTML5 structure (`header`, `section`, `article`, `footer`) with proper H1, H2, and H3 hierarchy
- JSON-LD structured data (WebApplication schema)
- Open Graph meta tags for social sharing
- Mobile responsive layout

## How to Deploy
1. Replace `YOUR-DOMAIN.com` in `index.html`, `robots.txt`, and `sitemap.xml` with your real domain.
2. Upload all four files to the root folder of your web host (or repository).
3. Hosting options:
   - **GitHub Pages:** push the files to a repository and enable Pages from the main branch.
   - **Netlify / Vercel:** drag and drop the folder into the dashboard.
   - **cPanel / shared hosting:** upload to `public_html` through File Manager or FTP.
4. Confirm that `https://YOUR-DOMAIN.com/robots.txt` and `https://YOUR-DOMAIN.com/sitemap.xml` open correctly.

## SEO Checklist
- [ ] Submit `sitemap.xml` in Google Search Console
- [ ] Verify the canonical URL matches your live domain
- [ ] Confirm the link to `https://sumhours.com/overtime-calculator/` is working in the second paragraph
- [ ] Test the page with Google PageSpeed Insights
- [ ] Check mobile usability in Search Console

## Customization
- **Colors:** edit the CSS variables in the `:root` block of `index.html`.
- **Fonts:** the page loads Playfair Display and Inter from Google Fonts. Replace the `<link>` tags if you prefer other fonts.
- **Multiplier default:** change the `value="1.5"` attribute on the multiplier input.
- **Standard hours default:** change the `value="40"` attribute on the standard hours input.

## Notes
- The article content is general information. Overtime rules differ by country, industry, and contract, so readers should confirm their specific rights with their employer or local labor authority.
- The page intentionally contains no phone number or call button, and only one outbound link (in the second paragraph of the article).

## License
All rights reserved unless you specify otherwise.
