# Space Trader decisions

One entry per decision, newest first. Research method: shared-mind `memory/game-research-method.md` (find what loved games do, grade the evidence, then decide). Research log: shared-mind `memory/game-design-references.md`. Do not edit old entries to hide a reversal; add a new entry that supersedes it.

Entry format: **Date · Decision.** Decided by. Why (research link). Rejected. Status. How it is checked.

> Older entries (28) are in [archive/DECISIONS-to-2026-11-16.md](archive/DECISIONS-to-2026-11-16.md); search by keyword.
> Archived entries:
> - 2026-11-16 · Footer difficulty keeps the pending pick; finder chips in two rows
> - 2026-11-16 · Market: trade rows first
> - 2026-11-16 · Give the post-guide player one concrete next move
> - 2026-11-16 · Put the first flight in the phone dock and keep the guide honest
> - 2026-11-16 · Keyboard locks explain, and transaction figures keep their meaning
> - 2026-11-16 · One world clock (per elapsed day), quotes from the same maths as the action, validate whole imports, Water does not count
> - 2026-11-16 · Save integrity first: one effective-stats function, validate what the game can produce, repair rather than reject
> - 2026-11-16 · Every dimmed button explains itself on tap (central mechanism)
> - 2026-11-16 · Accepting a job always says where to deliver, with a "Show me where" button
> - 2026-11-16 · Message cards are 44px tappable with one optional action; travel lines are warm, dry and shuffled
> - 2026-11-16 · Locked event options show the reason on the option and answer a tap
> - 2026-11-16 · Artwork direction (OPEN, awaiting Sean)
> - 2026-11-16 · Event messages are sticky and stack at the top; routine confirmations time out
> - 2026-11-16 · Locked ship cards lead with "Show me where", not a disabled Buy
> - 2026-11-16 · Reserved cargo bays are announced at accept and droppable in the hold card
> - 2026-11-16 · Refuel in the Inspect card keeps the card open
> - 2026-11-16 · Celebrations scale with the win; no spinning rays
> - 2026-11-16 · Escort pilot cards open a profile with Hire
> - 2026-11-16 · Warp scene does not shake as a whole
> - 2026-11-16 · Reward cards give one next step; overlays never cover a main button
> - 2026-11-16 · Show crisis flames and job counts on map planets
> - 2026-11-16 · Phone Travel lives in the bottom pill (`#dock-hint`)
> - 2026-11-16 · Navigation tab: first-screen rule and height caps
> - 2026-11-16 · Vessel card replaced by a HULL tile with ship thumbnail
> - 2026-11-16 · Duplicate panels removed; one compact destination panel; jobs as one-row list (best highlighted)
> - 2026-11-15 · Use "Space Trader" naming everywhere
> - Open
> - 2026-11-16 · 0.25.4 · Secondary panels take less room

## 2026-11-23 · Remove the rival race

Decided by Sean ("drop it") after Claude flagged that the opt-in race from 0.16.0 conflicts with his rule against persistent rivals. Removed the option, strip, prize and race bonus; kept the local leaderboard. Old saves drop the rival field on load. Rejected: keeping it opt-in. Status: shipped in 0.26.12. Checked by `browser-preview/check-leaderboard.cjs`.

## 2026-11-21 · Keep the chart and travel on one screen

Sean requested a shorter Solar chart and a page that needs no scrolling. Keep the map and Trip panel together, fit the planets to the shorter viewport, and open chart tools, trip options, and the arrival receipt on demand. Keep distances, fuel, deadlines, and pirate risk visible for the selected port. Shrinking all labels and controls would reduce readability and make planet selection harder. Implemented in 0.26.11. Check the default Solar and Star views at desktop and phone sizes with `check-layout.cjs`. The layout follows the navigation patterns already reviewed in the [Endless Sky manual](https://github.com/endless-sky/endless-sky/wiki/PlayersManual) and [Elite Dangerous manual](https://hosting.zaonce.net/elite/website/assets/ELITE-DANGEROUS-GAME-MANUAL.pdf).

## 2026-11-20 · Return to the basics at port

Sean approved consolidating the everyday loop around Market, Chart, and Shipyard, drawing on Pieter Spronck’s retrospective discussion of excess screen switching. Put route and travel information in one Trip panel. Show the market rows ahead of optional port information. Keep a compact arrival receipt and put goals in Commander. More opens Jobs & stories, News, Crew, and Commander. Existing jobs and saves follow the same rules. Verify in Chromium by selecting and flying a route with a visible action and opening a secondary view. [Research log](https://github.com/SeanEricKnight/shared-mind/blob/main/memory/game-design-references.md) · [Spronck’s retrospective](https://www.eurosis.org/cms/files/proceedings_full/GAMEON2001BOOK.pdf)

### 2026-11-19 · First haul, piracy and optional adventures

Sean's playtest exposed a chart target that moved under the pointer and too much unrelated information before the first delivery. The hover style removed the transform that centered each port. Position the target independently of button feedback. During the first haul, show the destination, payout and available action. Keep difficulty settings, the full checklist and retirement details available on request.

Factorio's triggered tips and the opening area in Breath of the Wild suggest introducing systems as the player encounters them. No Man's Sky keeps optional missions in a log and lets players select what to track. Into the Breach supplies a counterexample to indiscriminate simplification: threat information is essential before a consequential choice. Keep combat odds, fuel and costs visible. These are design precedents. Whether players find the first delivery easier still requires observing first-time players.

Give pirate sightings a port and a date from an actual interception. Use the shipyard art in combat so a player can recognize their hull. Pirate hull and paint stay consistent across a fight. A later two-stop recording recovery adds a navigation challenge accessible to an unarmed trader.

Sources: [Factorio developer notes](https://factorio.com/blog/post/fff-361), [Nintendo Explorer's Guide](https://media.nintendo.com/zelda/breath-of-the-wild/assets/ExplorersGuide.pdf), [No Man's Sky Atlas Rises](https://www.nomanssky.com/atlas-rises-update/), [Into the Breach developer description](https://store.steampowered.com/app/590380/Into_the_Breach/).

## 2026-11-16 · Next event work: state-reactive events first (built in 0.26.0; research redone with 71 sources)
Decided by Claude's recommendation; **approved by Sean** (2026-11-16, by sending the build prompt and saying "move on"). Scope built: seven events react to state plus a rare tier of 3, no landing news, no recurring characters. Why: the earlier event decision rested on thin research and Sean asked for 50+ sources before further changes; 71 graded sources collected (shared-mind game-design-references.md, 2026-11-16 entry). Findings: state-gated events and weighted draws are standard (Old World, FTL, RimWorld, Stellaris); players habituate and click remembered events (Stardock forum, observational); novelty drives dopamine response (measured) but repeats are less dull than predicted (O'Brien 2019, measured), so variants beat raw count; peak-end supports a small rare tier. Evidence grade: designer opinion and observation for design; lab-measured for psychology; no direct test on events. Options: (1) cargo/reputation/crew/fuel-reactive events, recommended; (2) rare tier; (3) landing news; (4) recurring characters. Rejected for now: 3 and 4 (more save state and content, thinner evidence). Status: built in 0.26.0. Rare tier: 8% chance per event from tier 2, each once per game, never in the bag. Open: not played in a real browser or by a player yet; the saved-choice complaint was not reproduced (Sean did not remember which button was greyed). How it is checked: browser-preview/check-incidents.cjs per-choice checks plus a playtest of 10 trips.

## 2026-11-16 · Event variety: shuffled bag, ten new travel events, no back-to-back repeats (0.23.5 to 0.23.6, duplicate title fixed in 0.25.5)
Decided by Sean ("make this happen i approve" after Claude proposed a pool of 25 to 30 events and a shuffled bag), research by Claude. Why: the same distress call came twice in a row because the game rolled one of 5 events with a plain random number. Research (shared-mind `memory/game-design-references.md`, 2026-11-16 "random events that do not go stale"): sampling without replacement avoids repeats (observational, one procgen note); FTL players say events turn predictable after about 30 hours (observational reviews); Sunless Sea gates events by player state (design essays); "rhythm outlasts novelty" (opinion). Evidence is weak: forum posts and essays, no game experiments, and Claude did not review the games' own event systems or dev talks as the method asks. Rejected: pure random rolls; a rare tier and landing-port news events (not built yet). Status: built in 0.23.6; 0.25.0 later added 24 tiered events on top. How it is checked: `browser-preview/check-incidents.cjs` (every choice runs, bag shows each event once, never twice in a row).

## 2026-11-16 · Choice cards state cost and payoff up front; story and exact payout come after the click (0.23.5)
Decided by Sean ("yes, do that"), research by Claude. Why: UCSD experiments (measured, about 6,700 people) found most people want risk or reward information before choosing, and seeing risk first lowered engagement; information-gap theory says keep a curiosity gap (Loewenstein, observational); Telltale and Papers, Please design essays argue for ambiguity in story outcomes (opinion). Rule: numbers are never ambiguous, story can be. Rejected: spelling out the story under each button; hiding payoffs until the click. Status: built in 0.23.5 (distress call wording, lock reasons); the same pattern was reused for all new events. How it is checked: `check-incidents.cjs` for greyed-out reasons; no player test of the wording yet.

## 2026-11-16 · Hull warnings, a reason to go home, tiered events, one primary button per card
Decided by Sean ("approved" on each request), research by Claude. Why: low-health feedback research says show state distinctly and early, with the fix and its cost beside it (about 20 sources); hub and home-base design says a home must give something other than a discount, ideally recognition of what you did while away (about 30 sources: Hades, Sunless Sea, Pirates!, hub-and-spoke notes); button hierarchy guidance says one primary action per view, explain disabled states, group secondary actions (about 50 sources); FTL, Slay the Spire and RimWorld event design say vary the kind of decision, escalate with progress, never repeat back to back (about 40 sources). Chosen: amber/red hull states plus one sticky toast per level drop; Homecoming bonus of 75 cr per newly charted port and 10 free hull after 3+ days away; 24 events in tiers by jumps and difficulty with scaled stakes and falling odds; port card with one primary button. Rejected: a screen-red vignette (too loud for a trading game), a flat daily home income (rewards waiting, not travel), random-only event difficulty (RimWorld's own players complain it ignores context). Status: built in 0.25.0. How checked: `npm test` (all pass), headless Chrome at 390 px for the hull note, Homecoming payout (+225 cr, +10 hull for 3 new ports) and port card buttons, and a loop running every choice of every event at three difficulties and three jump counts (711 runs, no errors).

## 2026-11-16 · Atlas toast shows the payoff and the next unseen port; pins on the star chart
Decided by Claude, delegated by Sean ("do this and these things"). Research already logged in shared-mind (fog of war as invitation, completion, modest first-visit payoff, next-unvisited suggestion). Reused Homecoming as the payoff instead of a second reward. Rejected: dock cash bonus (double payout, economy untouched). Status: built in 0.25.1; check-firstrun.cjs. Open: not seen on a real phone.

