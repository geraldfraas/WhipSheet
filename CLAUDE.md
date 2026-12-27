# Whip Sheet: notes for Claude

Browser tool: a vote count tracker for the 49 Nebraska senators. Separate repo in Cameron's Toolkit, alongside Bill Compare and NERedliner.

## Rules from the owner
- Single self-contained `index.html`, runs in the browser, no CDN or npm dependencies. All non-ASCII characters escaped (a server once announced the wrong encoding and garbled them).
- Counts, notes, names and settings live only in the visitor's localStorage. Nothing is uploaded. Do not add features that send data anywhere.
- The owner's own name stays off the pages. No "not official" disclaimer. The privacy blurb and roster note at the top of the page were removed at the owner's request (12/19/2026); do not add them back.
- The footer carries a joke the owner asked for: "Trust at your own peril: a firm yes is only firm until the roll is called." (changed from "roll call" 12/21/2026 at the owner's request). Keep it.
- Google Tag Manager (GTM-58H94WWH) is on every live page, so it is in `index.html` head and body, per the owner's standing rule. Note for the owner: this page records vote counts, so remove GTM here if privacy matters more than analytics.
- Contact and Ko-fi (12/20/2026, owner's request): below the footer lines, a "Contact" link (mailto:developer@cameronstoolkit.com, subject "Whip Sheet") and an "Appropriate Some Funds" button, centered and hidden when printing. The Ko-fi button is a PLAIN LINK to https://ko-fi.com/K7R42CSOQA. Do NOT use Ko-fi's widget script here: any outside script can read the visitor's counts and notes, and the owner's rule (12/20) is that the donation button must not run code on pages with confidential information.
- Hosting: GitHub Pages, branch `main`, custom domain `whip.cameronstoolkit.com` (the `CNAME` file). DNS is at Cloudflare, "DNS only" (grey cloud), like the other tools. Keep the descriptive title, meta description and "part of Cameron's Toolkit" footer; they help the page read as legitimate to scanners.

## Decisions (12/19/2026)
- Roster: 49 seats for the 2027 session, as pasted by the owner (holdovers, re-elected and senators-elect). Party is not shown (the Legislature is nonpartisan). The page does not show holdover/senator-elect status or who a senator replaces; the owner did not want it.
- Positions: Yes, Lean yes, Undecided, Lean no, No; unmarked means Unknown. Clicking the active position clears it.
- Thresholds: passage 25, three-fifths 30, cloture and emergency clause 33. Verified 12/20/2026 against the sources below (all of 49 members elected: majority = 25, three-fifths = 29.4 so 30, two-thirds = 32.7 so 33). The owner can edit them on the page. The "Restore default vote numbers" button and the "numbers needed are editable ... Blocks at" note under the totals were removed 12/21/2026 at the owner's request; do not add them back. The status line reads "Short by N even if every lean holds true" (was "comes yes").
  - Passage, majority of members elected: Nebraska Constitution Art. III-13.
  - Emergency clause, two-thirds of members elected: Art. III-27.
  - Veto override, three-fifths of members elected: Art. IV-15. (Three-fifths for constitutional amendments, Art. XVI-1, was not re-checked.)
  - Cloture, two-thirds of the elected members: Rule 7, Sec. 10(b), Rules of the 109th Legislature (2025-26). A 2025 rule change about "present, not voting" did not change the cloture number.
  - RECHECK in January 2027: the 110th Legislature adopts its own rules for 2027-28, so the cloture number is a rule, not constitutional, and could change. The other numbers are constitutional.
- Names: `parseName` splits "First Last", "Last, First" and handles suffixes and particles (von, van, de la). A two-word last name must be typed as "Pansing Brooks, Patty" in Edit roster. Last-name-only display adds a first initial when another senator's last name is the same or one letter away (both six or more letters), so Andersen and Anderson show as "Andersen, B." and "Anderson, T."; if the initial also matches it falls back to the full first name.
- Sort: By district, Roll call order (last name, then first name), Reverse roll call (exact reverse). No special ordering for a presiding officer is modeled.
- Work mode (12/20/2026, owner's request): a "Work mode" checkbox in the toolbar (saved in localStorage as `whipsheet.work`, off by default). When on, the list is grouped after the chosen sort: group 0 = no position or Undecided (top), group 1 = Lean yes or Lean no (middle, directly above the firm votes), group 2 = Yes or No (bottom). Yes and No share the bottom group on purpose ("the same for the hard yes as the hard no"). Inside each group the chosen sort (district, roll call, reverse) still applies. Group headings with counts show on screen and in print. Marking a position re-renders the list at once so the senator moves; the clicked button keeps focus (`preventScroll`) and a status message says "Moved down/up" when the group changes. Print and CSV use the same order (`orderedRoster()` is the one place that decides it). Notes typing does not re-sort. Tested with Playwright in headless Chrome (grouping, regrouping, clear, reload, reverse sort, filter, CSV order, print, 320/390 px light and dark).
- Filter "Not a firm yes" hides only Yes; a row stays on screen after it is marked until the list re-renders.
- Destructive buttons (Delete count, Clear this count, Restore original names) open a confirmation dialog that says what is lost.
- "Prepared by": optional, max 80 characters, saved in localStorage. Print shows "Prepared by ..." under the count name and date. CSV gets Prepared by, Count and Date lines above the table only when it is filled in; otherwise the CSV is a plain table. CSV cells starting with = + - @ get a leading apostrophe.
- Print: forced light palette, hides controls, (12/21/2026, owner's request) fits one page: compact summary, senators in two columns (one line each: district, name, position), a `*` after the name of any senator with a note, and all notes listed below the names (`#printNotes`, built by `renderPrintNotes()`). Many long notes may spill to a second page. Colors are set to print even when the browser's background graphics option is off.

## Testing notes
Checked in headless Chromium only: marking, totals, filters, search, sort, names, counts, CSV, backup/restore, confirm dialogs, print to PDF, phone widths 320 to 390 with no sideways scroll. In that test browser, data saved just before a page reload was lost in roughly 2 of 18 full runs; a blank page with no code of ours lost it at a similar rate, so it looks like the test browser and not this page. Not yet seen in real Firefox or Safari.

## Shared look (12/27/2026)
At the owner's approval the page uses the home page (Tactile) theme via the shared toolkit.css / toolkit.js (inlined in index.html), with one "Are You Sure?" pop-up style. Screen only; print is unchanged.
