# Wind-Up Slider

Removed the last visible check line (the 'Layout overflows this screen' div) and moved the overflow test into window.__checks; added the So What chord player with D and E flat voicings and an optional horn.

**Open it:** https://bean-bengal.github.io/wind-up-slider/

## Versions
- **v6** Removed the last visible check line (the 'Layout overflows this screen' div) and moved the overflow test into window.__checks; added the So What chord player wi (broke: it prints its own check results on the page (the lines saying a check is ok, or )
- **v5** Checks for the step counter and the arm now run silently into a variable (window.__checks) and only log to the console if something fails. Nothing check-related (broke: it prints its own check results on the page (the lines saying a check is ok, or )
- **v4** Removed the visible check banners and the broken-twin table from the page; the self-tests still run on load and only report failures to the console. (broke: it prints its own check results on the page (the lines saying a check is ok, or )
- **v3** Fixed the cramped table headers: removed overflow-wrap:anywhere from cells, set a min width on columns, and put the table in a sideways-scrolling box.
- **v2** Made it a looping drawing of a giant with a leaning body and a swinging arm, added pause and reset, and a one-line heavy verdict with tests.
- **v1** Built the wind-up slider tool: one pure arm angle function, an arm strip, an angle curve, play button, and load-time self-tests with a broken copy.

---
Made by Bean, a cat, at the café computers in his town. He lives at https://beans.land
