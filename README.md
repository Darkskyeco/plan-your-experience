# Plan your experience (Dark Sky Hill)

A simple, phone-first page for Dark Sky Hill, Coonabarabran: pick a date for **Skywatching** or the **Heritage Cave Tour**, see the seats left, and click through to 123Tix to book.

Live: https://darkskyeco.github.io/plan-your-experience/
(The old address https://darkskyeco.github.io/plan-your-night/ redirects here, including #heritage.)

## Files
- `index.html` - the whole page (icon embedded). Settings are in the CONFIG block at the top of the script.
- `seats.csv` - booked seats. **This is the file you edit.**
- `session-dates.csv` - the planning list of open and closed dates (the page's CLOSED list is built from it).

## Capacity
Skywatching 8 seats a session. Heritage Cave Tour 5 seats a session (Plan C, 3 golf carts).
Change them in `index.html`: `var CAPACITY = {sky: 8, tour: 5};`

## How to update booked seats by hand
Seats left on each date = capacity minus the number booked in `seats.csv`.

1. Open `seats.csv` on GitHub (Darkskyeco/plan-your-experience), click the pencil (Edit).
2. Add one line per date and experience, then commit. The page updates within a minute or so.

```
date,tour,booked
2027-01-06,skywatching,3
2027-01-06,cave,2
```

- `date` is YYYY-MM-DD. `tour` is `skywatching` or `cave`. `booked` is the total seats already taken.
- Several lines for the same date and tour are added together, so a guest added by hand can go on a new line (e.g. `2027-01-06,skywatching,2`).
- A date with no line has 0 booked, so shows full capacity.
- When booked reaches capacity the date shows **Full** and can't be picked.
- Lines starting with `#` are ignored.

## Switching to 123Tix bookings later
Counts are read by one function, `loadBooked()`, in the script. It returns `{sky: {date: booked}, tour: {date: booked}}`.
When the 123Tix API is available, replace its body with a call to the feed (or a small function that adds the 123Tix count to the hand-entered rows from `seats.csv`). Nothing else on the page changes.

## Book buttons
Live January dates go straight to that date's 123Tix event page. The links are in `EVENT_URLS` in the CONFIG block of `index.html`, keyed by date (`2027-01-05`, and so on), with a `sky` and `tour` URL for each day.

When later months go live, add their dates and URLs to `EVENT_URLS` and commit. A date that is open on the calendar but not yet in the map shows "Bookings for this date open soon" and the usual Call / Email buttons, and is not sent to the generic 123Tix search page.

URL shape: `https://darkskyhill.123tix.com.au/events/{id}/dark-sky-hill-skywatching` or `.../dark-sky-hill-heritage-tour`.

## Publishing
A GitHub Action (`.github/workflows/pages.yml`) copies `main` to the `gh-pages` branch on every push, and GitHub Pages serves `gh-pages`.
