# notion-clocks

Three analogue world clocks — Toronto, London, Sydney — as a single static page,
built to embed in a Notion `/embed` block.

Live: https://sim1784.github.io/notion-clocks/

- One HTML file, no dependencies, no build step, no third-party host.
- Timezones handled by `Intl.DateTimeFormat`, so DST is correct in all three
  zones without maintenance.
- Faces go black outside 07:00–22:00 local, so you can see at a glance who is asleep.
- A `+1d` / `−1d` tag appears when a city is on a different calendar day to Toronto.
- Adapts to light and dark via `prefers-color-scheme`.

Design follows the Braun BC/BNC wall clock language (Dietrich Lubs / Dieter Rams):
black or white face, 60 minute ticks, white hands with a luminous inlay,
yellow second hand and hub. Not affiliated with Braun.

## Changing the cities

Edit the `CITIES` array at the top of the script in `index.html`. Use IANA
timezone names. The entry marked `base: true` is the one day offsets are
measured against.
