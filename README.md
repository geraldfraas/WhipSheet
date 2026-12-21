# Whip Sheet

A browser tool for tracking where each of the 49 Nebraska senators stands on a bill and watching the running count against the votes needed. Part of Cameron's Toolkit.

Live at https://whip.cameronstoolkit.com/ (GitHub Pages, branch `main`, domain set by the `CNAME` file).

## What it does
- One row per senator with Yes, Lean yes, Undecided, Lean no and No, plus a notes box.
- Running totals and three "votes needed" boxes (passage 25, three-fifths 30, cloture and emergency clause 33). The numbers are editable on the page.
- Several named counts (one per bill), duplicate a count for what-ifs.
- Name display: First Last, Last First, or last name only (a first initial is added when two last names are alike, for example Andersen and Anderson).
- Sort by district, roll call order (last name A to Z) or reverse roll call.
- Work mode (checkbox): firm yes and firm no move to the bottom, leans sit directly above them, and senators with no position or undecided stay at the top, so a group can work down the list and revisit leans. Print and CSV follow the same order.
- Filter by position, "Not a firm yes", or "Has notes"; search by name, district or notes.
- CSV download, print, and backup/restore of all counts as a file.
- Optional "Prepared by" name or organization, shown at the top of printouts and at the top of the CSV.
- Edit roster to correct a name if membership changes.

Everything is saved in the visitor's browser (localStorage). Nothing is sent to a server.

## Files
`index.html` is the whole tool: one self-contained file with no outside libraries. Edit it directly. `CNAME` sets the custom domain. `README.md` and `CLAUDE.md` are excluded from the website by `_config.yml`.

## Still to do
- Vote thresholds were checked 12/20/2026 against the state constitution and the 109th Legislature's rules (see CLAUDE.md). Recheck the cloture number once the 110th Legislature adopts its rules in January 2027.
- Roster is as supplied on 12/19/2026 for the 2027 session. Update it in `index.html` (the `ROSTER` list, first name and last name) if membership changes.
- Only checked in Chromium (light, dark, phone widths). Not yet seen in real Firefox or Safari.
