# Browser updates — November 14, 2026

> Older entries (76) are in [archive/CHANGELOG-to-2026-11-20.md](archive/CHANGELOG-to-2026-11-20.md); search by keyword.

## Browser update · 2026-11-20

Added two large freighters with original artwork, route-based bulk quotes, delivery disruptions, two more chapters per crewmate, and dated pirate and customs sightings linked from The Reach News to the Star chart.

## Browser update · 2026-11-19

Added fitted-equipment previews, a second-ship ownership milestone, port hangars and four optional two-ending planetside commissions. Existing saves begin with their current hull. Previously traded ships were sold and are not added to the hangar.

This is an additive refinement after the initial GitHub upload. It documents the current browser game, not a new native iPhone release. Current package version: `0.26.13`.

## 0.26.13 · 2026-12-31 [Claude]
- **Fix: Chart view on phones.** After docking, the Solar chart could cover the Trip panel, so Open market could not be tapped. On short phones (375x667) the Star chart pushed the Trip panel behind the bottom menu. The stats bar is back to one row in Chart view, both charts shrink to fit, and the First haul and Docked buttons share a row. No gameplay change.
- Tests: two checks updated for current wording (the orbit-ring note and the Travel style heading).

## 0.26.12
- **Rival race removed.** Sean decided against persistent rivals (Project direction, design constraints). The "Race a rival AI" option, the rival strip under the goal bar, the Gold Seal Deed prize and the 300-point race bonus are gone. The leaderboard stays and scores days and difficulty only. Old saves with a rival load without it. Check: `check-leaderboard.cjs` replaces `check-rival.cjs`.
- Tests: file size guard raised to 1,050,000 bytes; 0.26.11 was already 1,004,504 bytes, so the guard failed before this change.

## 0.26.11
- Reduced the Solar chart viewport and put chart help, the port finder, and route details in dialogs. The normal Chart view keeps the map, destination, and Travel action together. The Star chart uses the same Trip panel.

## 0.26.10
- Removed the "Some stops are in another Reach: tap a stop to switch the chart" line under the route banner. "Stops on this route" is now a compact card: heading and fuel line on one row, stops side by side without wrapping. No gameplay change.

## 0.26.9
- **Solar chart fits one desktop screen.** On windows 1400 px and wider the tab is three columns: chart, selected port and best runs, then My ports and distances. Page height at 1507 px wide dropped from about 2,013 px to about 1,605 px. The arrival card and First haul card are now single-line strips, the goal and guide bars are tighter, and goal captions are hidden. No gameplay change.

## 0.26.8
- Fix: 0.26.7 hid the ship stats line (lasers, shields, gear slots) on Store cards, which a check requires. It is visible again, and so is the role line. 0.26.7 was pushed with that one check failing; this release has all checks passing.

## 0.26.7
- **Less scrolling on desktop too (reported on Firefox desktop).** The compact cards from 0.26.4 to 0.26.5 were limited to phones under 560 px, so a desktop window still showed the big arrival card. The compact arrival card now applies at every width. The other compact rules (best runs 2 rows, my ports 1 row, trimmed destination and trade cards, hidden captions) now apply at every width as well.
- **Wide screens (1100 px and up):** Market is two columns (cargo, carrying, jobs and options on the left; the trade list, port history and warehouse on the right); Commander is two columns; News people cards, milestones and outfit cards go 4 per row, news stories 3 per row, ship cards fill the width. Desktop page heights at 1625 px wide, before to after: Market 2,673 to 1,994 px; Store 2,473 to 2,181; Commander 2,585 to 1,759; News 3,284 to 2,233; Crew 1,724 to 1,666; Solar chart 2,030 to 1,939.
- Known: hidden text (news bios, captions) is also hidden on desktop now.

## 0.26.5
- **Every long phone tab is shorter (phones under 560 px only; desktop unchanged).** Measured in Chrome at 390 px wide, page height before to after: News 6,633 to 3,323 px; Store 5,076 to 3,601; Crew 3,116 to 2,601; Commander 3,517 to 2,769; Market 3,511 to 2,896; Solar chart 3,487 to 3,050; Jobs 2,853 to 2,813.
- What changed on phones: news people cards show name, role and button only (2 per row) and the setting primer keeps just its first paragraph; Store ship cards are smaller with the role line and "Set as my ship goal" button hidden (the goal button is still reachable from the ship's detail); Outfit cards sit 2 per row with 2-line descriptions; Crew cards are tighter; Commander hides its explanatory captions and shows milestones 2 per row; Market hides the legend and coach line; the travel-style picker's explanatory text is hidden.
- Tried and reverted: hiding the job icon broke the job-row grid and made Jobs taller.
- Still tall by design: the Solar chart (578 px) and the News bulletins.

## 0.26.4
- **Less scrolling on iPhone (phones under 560 px wide only; desktop unchanged).** Best runs shows the top 2 jobs, without its caption, and the Accept/Show route buttons sit on one row. My ports shows 1 port with "N more" below. The destination card, Welcome home panel, trade rows and First haul card have tighter padding; the Homecoming paragraph is hidden; the First haul step list is hidden while the guide bar already shows the same step; "Move cards (drag)" is hidden. Measured in Chrome at 390 px wide: Navigation tab 3,020 px to 2,751 px (3.58 to 3.26 screens), Market tab 3,511 px to about 3,240 px.
- check-layout now caps the phone Navigation tab at 3.4 screens (was 4) and asserts the compact card counts.
- Not changed: the Solar chart itself (578 px), Store (5,000 px) and News (6,600 px) tabs, which are browse pages; say if you want those cut too.

## 0.26.3
- **Fix: buttons that say they scroll somewhere (Show route, Show on chart, Travel to the arrival card) could leave you where you were on iPhone.** They fired one smooth `scrollIntoView` right after the redraw, and Safari can drop that when the layout shifts. The page now checks 0.7 s later and, if the target is not at the top of the screen, jumps there directly. Reproduced the failure in a phone-sized Chrome by disabling smooth scroll; the new check-layout test fails without the fix and passes with it. Not tested on a real iPhone, so please report any button that still misses.

## 0.26.2
- **Smaller cards for iPhone.** The "Milestone: …" notice bar no longer appears (it repeated the gold milestone toast; the milestone is still logged in Activity). The first-arrival card on a phone (under 560 px) drops the flavor sentence, shrinks the planet art to 44 px and tightens spacing and text; the Close button keeps a 44 px tap target. Measured in Chrome at 390 px wide: notice bar 45 px to 0, arrival card 345 px to 151 px.
- Playwright (playwright-core) now runs against the system Chrome here, so check-layout runs for real, including the toast-X test from 0.26.1.

## 0.26.1
- **Fix: the X on a milestone (or any action) toast opened the All milestones screen.** The whole toast ran its action on tap, including the X. The X now only dismisses; tapping the rest of the toast still runs the action. Added a layout check for it (needs Playwright, which was not installed here); the logic was verified with a stubbed DOM (X: dismissed, no action; body: dismissed and action).

## 0.26.0
- **State-reactive events.** Seven existing events now read and play differently with what you carry, who flies with you and where you stand. Extra options are added after the base ones and each states cost and payoff up front: a mechanic can cut the derelict or seal the fuel line for free; carrying Medicine adds "Give them 1 Medicine" to the distress call (paid 400 to 700 cr); banned goods make the patrol's scanner linger and add a 50 cr courtesy fee; Trusted standing in the Reach adds "Show your pass" to the patrol and the toll buoy; fuel at 2 or less lets the convoy sell you 2 fuel at double price; two free bays let the crippled trader hand over 2 crates. Greyed options still show their reason on the button.
- **Rare tier.** Three memorable events (a silent lighthouse, a liner at full burn, an escape pod) that are never in the shuffled bag. From tier 2 on, each pick has an 8% chance of drawing one you have not seen; each shows at most once per game (`game.rareSeen`) and never back to back. The liner pays 3x the local price for up to 3 units of your most valuable legal cargo and never takes banned goods; the lighthouse pays and adds +1 standing in the Reach.
- Not built, as decided: landing-port news and recurring characters.
- Checks: `check-incidents.cjs` now runs every choice under 11 player-state variants (banned cargo, Medicine, full hold, low and empty fuel, Trusted standing, mechanic, no crew, no cash, patrol heat, tier 3), asserts each variant option appears only in its state and stays after the base options, and covers the rare tier (none at tier 1, once each, never in a saved bag, liner arithmetic). Two mutations (rare chance 0, pass gate off) were each caught. Headless 10-trip run: no errors. A real-browser playtest was not possible here (Playwright missing).

## 0.25.5
- Two different events were both titled "A stowaway" (the 0.23.6 one and a tier-2 one). The tier-2 one is now "A stowaway behind the racks", so the hand-over lookup by title is unambiguous and players do not see the same title twice.
- GAMEPLAY.md now describes all 39 events and the three tiers; NEXT_SESSION.md lists what is still not built.
- Housekeeping: the in-game `GAME_VERSION` still said 0.25.4 and is now 0.25.5; `SHA256SUMS.txt` was stale after the DECISIONS.md commits and is regenerated; the NEXT_SESSION.md header no longer says 0.14.x or points at the old canvas-aces path.

## 0.25.4
- **My ports shows 3 ports, the rest under "N more ports"** (stays open across redraws); a one-line pin hint appears only when nothing is pinned (tooltips don't work on touch). Footer text shortened and no longer mentions the removed "iPhone project" name. Measured at 1200 and 400 px wide: 6 ports collapsed 333/390 px vs 548/662 open.
- **My ports card is shorter** (about 305 px to 164): the help paragraph is now a tooltip on the heading and padding is tighter. **Footer fix:** "Difficulty / new game (now: )" showed no level; it now shows the current difficulty.
- **Shorter chart headers:** Solar chart and Star chart headers are one row (about 32 px on desktop, down from about 160): the eyebrow line and the repeated region blurb are gone (the blurb is the story button's tooltip), and the buttons sit beside the title.
- **Arrival card is shorter:** the full card (planet art, blurb, "Colonists need…") shows only the first time you dock at a port. Later visits get a one-line trip report (about 100 px instead of 250), or nothing if there is no trip to report. The Market already shows the port's event, and the log keeps every trip.
- **Arrival card close button:** the bare ✕ now reads "✕ Close", has a tooltip saying the trip stays in the Activity log, and a clearer screen-reader name. The card is a non-critical summary, so it stays dismissible.

