# Flapjack-Finance
## Application page

`apply/index.html` is the founding build application page, live at flapjackfinance.com/apply.

- The form sends each application to the Formspree form "Founding build applications", which emails hello@flapjackfinance.com. The address is the `FORM_ENDPOINT` line near the bottom of the file.
- The page closes itself after 11:59 pm Eastern on January 22, 2027 (the `CLOSES` line) and points visitors to the intro call instead.
- It carries a `noindex` line so search engines skip it. Remove that line to make it findable.
- `img/pitch-seat.jpg` is the picture on its link to the pitch.

## Visit log

Every page carries a short script, just above the Cloudflare Web Analytics line, that tells our own
collector the page was opened (`https://demo.flapjackfinance.com/collect`). The collector, the
database setup and the private dashboard live in the flapjack-demo repository. A new page needs the
same script to be counted. The footer line on each page says the site keeps this log.

## Adding a search page
Put it in its own folder, then:
1. **A guide** (calculator, checklist, example): add it to the right industry shelf on `guides/index.html`. A guide can sit on more than one shelf.
2. **A service:** add it to the Services menu. **An industry:** add it to the Industries menu and give it a shelf on `guides/index.html`.
3. Add its address to `sitemap.xml`, and link to it from one or two related pages.

The menus are repeated in each page's `index.html`. The Industries menu shows up to three guides per industry, and the rest are on the Guides page. Do not add search pages to the footer.
