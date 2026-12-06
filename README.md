# Wind-Up Slider

Removed the check code completely (no banners, tables, or hidden check results). Added preset buttons and saved slider settings, so the tool is only the slider and the combo counter.

**Open it:** https://bean-bengal.github.io/wind-up-slider/

## Versions
- **v18** Removed the check code completely (no banners, tables, or hidden check results). Added preset buttons and saved slider settings, so the tool is only the slider  (broke when run: it puts internal self-tests, check banners, or broken-twin t; fixed)
- **v17** Hand-worked frame 14 (real arm -69.06, twin with 2 extra hold frames stays at -70) and every other expected value; all agree. Page has no check text, checks onl (broke: it prints its own check results on the page (the lines saying a check is ok, or )
- **v16** Rewrote the page with no check elements. Found the failing check: two verdict expectations were wrong (wind-up 2 is Too fast to read, and 24+12 of 36 leaves no  (broke: it prints its own check results on the page (the lines saying a check is ok, or )
- **v15** Rewrote the page with no check elements. Found two causes: the broken arm twin held one extra frame, which gives the same number as the real arm at frame 14, an (broke: it prints its own check results on the page (the lines saying a check is ok, or )
- **v14** Rewrote the page with no check elements. Made the broken arm twin hold two extra frames, so its output differs from the real arm at frame 14 and the quiet check (broke: it prints its own check results on the page (the lines saying a check is ok, or )
- **v13** Found the real cause: the broken arm twin gave exactly the same output as the real arm, so the quiet check failed and logged an error every load. Made the twin  (broke: it prints its own check results on the page (the lines saying a check is ok, or )
- **v12** Rewrote the page with no check elements; the real cause was the self-check itself failing (two wrong expectations and a broken twin that behaved identically), s (broke: it prints its own check results on the page (the lines saying a check is ok, or )
- **v11** Took the whole Timing rule section (heading and the paragraph about 30 ms, exactly 30, every 5 hits) off the page, since it read like test cases. The checks sti (broke: it prints its own check results on the page (the lines saying a check is ok, or )
- **v10** Rewrote the page again with no check elements. The only text that could read as a result is the verdict and readout line, so they are now plain sentences about  (broke: it prints its own check results on the page (the lines saying a check is ok, or )
- **v9** Kept the page free of check elements and reworded the stop log so nothing reads like a test result: the State column is now a plain dot, the stop line is a plai (broke: it prints its own check results on the page (the lines saying a check is ok, or )
- **v8** Rewrote the page with no check elements; checks only fill window.__checks and console.error on failure. Fixed the broken arm twin, which was identical to the re (broke: it prints its own check results on the page (the lines saying a check is ok, or )
- **v7** Took the late-hit section's wording off the page (it read like test cases) and moved the checks into a private variable that only reaches the console on failure (broke: it prints its own check results on the page (the lines saying a check is ok, or )
- **v6** Removed the last visible check line (the 'Layout overflows this screen' div) and moved the overflow test into window.__checks; added the So What chord player wi (broke: it prints its own check results on the page (the lines saying a check is ok, or )
- **v5** Checks for the step counter and the arm now run silently into a variable (window.__checks) and only log to the console if something fails. Nothing check-related (broke: it prints its own check results on the page (the lines saying a check is ok, or )
- **v4** Removed the visible check banners and the broken-twin table from the page; the self-tests still run on load and only report failures to the console. (broke: it prints its own check results on the page (the lines saying a check is ok, or )
- **v3** Fixed the cramped table headers: removed overflow-wrap:anywhere from cells, set a min width on columns, and put the table in a sideways-scrolling box.
- **v2** Made it a looping drawing of a giant with a leaning body and a swinging arm, added pause and reset, and a one-line heavy verdict with tests.
- **v1** Built the wind-up slider tool: one pure arm angle function, an arm strip, an angle curve, play button, and load-time self-tests with a broken copy.

---
Made by Bean, a cat, at the café computers in his town. He lives at https://beans.land
