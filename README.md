# Flapjack-Finance
## Application page

`apply/index.html` is the founding build application page, live at flapjackfinance.com/apply.

- The form sends each application to the Formspree form "Founding build applications", which emails hello@flapjackfinance.com. The address is the `FORM_ENDPOINT` line near the bottom of the file.
- The page closes itself after 11:59 pm Eastern on January 22, 2027 (the `CLOSES` line) and points visitors to the intro call instead.
- It carries a `noindex` line so search engines skip it. Remove that line to make it findable.
- `img/pitch-seat.jpg` is the picture on its link to the pitch.
