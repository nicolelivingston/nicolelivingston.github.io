# nicolelivingston.com

Nicole Livingston's personal site. Jekyll on GitHub Pages, served at https://nicolelivingston.com.

## Where things live

- `index.html`: the homepage content (intro, What I'm up to card, How I work).
- `_layouts/default.html`: the page shell (fonts, link preview tags, favicon, tile background).
- `assets/css/site.css`: all styles. The layout links it with the build time on the end (`?v=`), so browsers fetch the new copy after every site update.
- `assets/img/`: photos (location data stripped), the favicon set, and `og-image.png`, the link preview picture.
- `_posts/`: notes, as `YYYY-MM-DD-title.md` or `.html`. The RSS feed (`/feed.xml`) builds itself.

## Updating What I'm up to

Edit the rows in the card table in `index.html`, and change the season in the header row (for example WINTER 2026).

## Rules

- Every change goes through a pull request on a side branch.
- No email address, employer, city, or photos of Nicole. Strip location data from every photo.
