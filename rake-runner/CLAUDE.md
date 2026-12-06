# Rake Runner

A first-person mobile farming runner game, intended for the iOS App Store.
`index.html` is a complete, playable browser prototype (single file, HTML canvas, no outside dependencies: it works fully offline). Treat it as the reference for gameplay and tuning when building the real app.

## Goal for this project
Turn the prototype into a shippable iOS game (suggested: Unity or Godot, low-poly cartoon 3D), keeping the gameplay rules and numbers below unless the owner asks to change them.

## Core gameplay
- First-person view: the player holds a rake (only the rake is drawn, no hands or gloves). The rake's teeth are drawn reaching the far edge of its Perfect band, so where it looks like it rakes is where it really rakes. Each rake stroke pulls the player forward. Stop raking, stop moving.
- **Swipe down or tap** = rake stroke. **Swipe left/right** = switch between 3 rows. Keyboard in prototype: ↓/space, ←/→.
- Stroke impulse: `v = min(17, v + 2.7 * rake.power)` (was 3.6; each stroke moves you about 2 m instead of 2.7 m); speed decays by `v -= v * 1.35 * dt`.
- Camera bobs with speed. No camera tilt when switching rows.
- Top-left corner while playing, under the crops-needed pill: the world name without its repeat numeral (e.g. "Tropical Beach", even on Tropical Beach II; the numeral only shows in menus) and "Level N · Round N" underneath, on every level and round. The Perfect streak text sits just below it.
- A yellow zone in front of the rake shows reach. A wider, shorter, brighter center band is the **Perfect** zone.
  - Pickup zone: z from 0.6 to `rake.reach`. Perfect zone: the same for every rake, the Rusty Rake's band: 1.22–1.78 m ahead (0.56 deep). Rakes with a longer reach can still pick up crops further away, but Perfects, rock CLANGs and hazard hits all use this one band.
  - When raking, crops in reach are preferred over rocks, and a crop inside the Perfect band (1.20–1.90 m, a little extra room at the far edge because crops are drawn standing up) is always raked first, so a crop in the band is always a Perfect hit, with every rake.

## Crops, coins, stamina
- **Rake strokes cost about 10.5% more stamina** (`RAKE_STAM_X = 1.3 × 0.85 ≈ 1.105`: it was +30%, then made 15% less): a stroke is 1.6 × 1.05 × 0.8 × 1.105 ≈ 1.49, raking empty ground ≈ 2.32 in total. Only rake strokes; the moving/standing drain, trips and CLANGs are unchanged.
- **All running speed is 20% slower** (`SPEED_X = 0.8`): each stroke's push, the Perfect boost (+3), golden carrot boosts (+5 / +8) and the top speeds (17 / 18) are all × 0.8. Stroke stamina and the moving drain are × 0.8 too, so stamina used per metre is unchanged; rounds just take about 20% longer. The speed numbers elsewhere in these notes are before this 20%.
- **All stamina costs are 5% higher** (`STAM_X = 1.05`): each stroke 1.68, a miss 2.63 in total, the per-second drain while moving or standing, a rock trip and a CLANG. The base numbers below are before this 5%.
- **Rocks take 25% more stamina** (`ROCK_STAM_X = 1.25`, on top of the 5%): a rock trip −19.7 (15 × 1.05 × 1.25, shown −20) and a CLANG −26.3 (20 × 1.05 × 1.25, shown −26).
- Stamina starts at 100 and drains while you move (amount per second depends on round, scaled by `min(1, v/8)`; no drain once speed drops below 0.5). Standing still drains 1 stamina per second (so stopping to plan isn't free); moving never drains less than a third of the full rate. Each stroke costs 1.6 stamina; a miss (a stroke that rakes nothing: no crop or rock in reach) costs 2.5.
- Crops: carrot, potato, pumpkin and corn (a tall stalk with a yellow cob). Corn appears in every round's mix (about 1 in 4 crops); adding it does not change how many crops a round has.
- Crops restore stamina: carrot, potato, pumpkin and corn +5 each, golden carrot +15 (+1 extra on a Perfect).
- Speed boosts: a Perfect hit +3 speed (cap 17); a golden carrot +5, or +8 if raked Perfect (cap 18).
- A golden carrot always pays at least 1 coin (then the rake and streak multipliers apply).
- Coins per crop:
  - Center (Perfect) hit: 35% chance of coins, and when it pays it is always 2 coins (65% nothing, 35% two coins). "Perfect!" always pops up on a Perfect hit, coin or not, with every rake.
  - Off-center hit: 25% chance of 1 coin, otherwise nothing (no message shown).
  - Then × rake coin multiplier, × 2 when on a streak of 5+ Perfects. Fractions pay out as a chance of one extra coin (1.25× on 1 coin = 25% chance of 2), so multipliers average out exactly.
  - The Perfect streak counts every Perfect hit in a row; it shows on screen from 3 as "x3 Perfect streak", then "x4", "x5"... going up 1 with each Perfect. From 5 on, a little coin badge "x2" sits beside it, showing coins are doubled. It ends when you rake a crop outside the Perfect zone, hit a rock (CLANG or trip), splash into a puddle (the Diamond Rake wading through does not end it), or let a crop pass unraked in your own row. Raking empty ground does not end it.
  - Every tap rakes the nearest crop in reach in your row, from the rake's reach down to 0.3 m (so a late tap, with the crop already under the rake head, still counts). A crop inside the Perfect zone is always picked first. Raking a crop outside the zone, early or late, ends the streak.
- Harvested coins fly up into the coin counter (custom gold coin icon, not an emoji).

## Hazards
- **Rocks**: raking only hits a rock if it is in the centre (Perfect) band of your row → −26 stamina (20 × 1.05 × 1.25, shown −26), "CLANG". Pitchfork smashes rocks instead.
- **Rocks/puddles when passing**: a hazard hits you while its centre is inside the bright Perfect band of the row you're steering to (nothing behind the band drags you). Swiping to another row before it gets you slides you past it; being in the next row is always safe. Rock = trip (−19.7 stamina, 15 × 1.05 × 1.25, shown −20, stop, and −4 coins: taken from the round's coins first, then the bank, never below 0). Puddle = speed × 0.35 with a burst of water droplets (Diamond Rake goes straight through).
- **Swipes**: a mostly sideways swipe (12px+) always changes rows and never rakes; everything else is a rake stroke.
- Never more than one crop per row; a second object in the same row is always a hazard. One row is always open.

## Levels (endless)
- Infinite levels. Each level = one farm theme with **5 rounds**, easy → hard.
- The level picker shows each round as "105 m · collect 15 crops · Easy" (the exact number of crops needed, not a percentage).
- Round goals (crops collected / crops in field), same every level. Rounds are shown only as "Round 1" … "Round 5"; the names below are internal (they pick the crop mix) and are never shown:
  1. Carrot Patch — 75% — Easy
  2. Potato Hills — 70% — Easy
  3. Pumpkin Patch — 65% — Medium
  4. Rocky Ridge — 60% — Hard
  5. Final Field — 55% — Expert
- After clearing round 5, the **Next level** button starts round 1 of the next level right away and shows text over the field for 3 s (then fades): "Now entering", "Level N", the farm name (e.g. Autumn Orchard) and "Round 1". No separate screen.
- A round is cleared by reaching the checkered finish gate with enough crops. Running out of stamina or arriving short of crops = fail.
- Difficulty: rounds 1→5 get clearly harder; each new level adds only 0.01% on top (multiplier h = 1 + L × 0.0001, so level 100 is 1% harder than level 1). Scaling (L = level index from 0, rd = round index 0–4):
  - length = round((105 + rd*50) × (1 − early) × h) meters, where early = max(0, 1 − L/19) × [0, 0.12, 0.15, 0.15, 0.30][rd]: rounds 2, 3, 4 and 5 are 12% / 15% / 15% / 30% shorter at level 1 (174 / 217 / 214 m instead of 205 / 255 / 305 m) and ease back to full length by level 20, so the long late rounds aren't stamina traps for new players (same crop count, so crops sit closer together)
  - **More rocks from Level 60 on** (`rockMore(L)`): the hazard rate is multiplied by 1 + 0.1 × log2(1 + (L − 58)/15) from Level 60, capped at 2 (L = level index from 0): Level 60 +1%, 100 +19%, 200 +34%, 1,000 +60%, 10,000 +94%, and it tops out at +100% from about Level 15,000. The extra hazards are all rocks (the puddle chance is divided by the same amount, so puddles stay about the same), and one row is always open as before. Measured rocks per 100 m (puddles in brackets), old → new: Level 100 7 → 10 (6 → 5), Level 1,000 6 → 11 (4 → 5), Level 10,000 6 → 16 (5 → 5), Level 100,000 5 → 16. A simulated player at 6–10 taps per second still passes 13–15 of 15 tries per level.
  - hazard rate = (0.22 + rd*0.06) × h', rising +0.06 across a round, where h' = h capped at level 1000 (at most 1.0999, i.e. +10%). Field length keeps using the uncapped h.
  - **5% more crops in every field** (`CROP_COUNT_X = 1.05`): crops in the field = round(base × 1.05), e.g. Level 1: 22 / 36 / 49 / 63 / 77, Level 2: 24 / 38 / 51 / 65 / 79. Crops needed is still worked out from the base count, so it did not change.
  - base crops = 21 + rd*13 + round(L × 1.5): 21 / 34 / 47 / 60 / 73 at level 1, then about +1.5 crops in every round for each level (level 2: 23 / 36 / 49 / 62 / 75; level 10: 35 / 48 / 61 / 74 / 87; level 100: 170 / 183 / 196 / 209 / 222). Rows are about 3 m apart and move closer (down to 1.3 m) when a field needs more crops; past that the field gets just long enough to fit them (length = max(normal length, ceil(crops × 1.25 × 1.3 + 12))), so the +1 per level never stops.
  - crops needed = round(min(ceil(crops × share), ceil(length × 0.3)) × 0.95 × 0.95 × 1.05 × 1.02 × 1.03) (5% fewer, another 5% fewer, then 5% more, 2% more and 3% more: about 0.4% under the base rule, every round of every level), share = 75 / 70 / 65 / 60 / 55% for rounds 1–5. The 0.3 crops-per-metre cap ("human pace") kicks in at high levels, so the share you must collect slowly drops (about 52% at level 100, 49% at level 1000) and the number needed stays humanly reachable while still rising every round and every level. The level picker and game-over text show the real share.
  - hazards bunch toward the end of each round: each row's hazard chance is multiplied by 1 − 0.4b + 1.2b·x² (x = how far into the round, 0–1), with b = 0.2 / 0.35 / 0.55 / 0.75 / 1.0 for rounds 1–5. This keeps a round's total about the same but moves hazards to the final third (round 5 at level 1: about 17 / 9 / 24 hazards by third).
  - smart hazards, more common in harder rounds and later in a round: trap rocks right behind a crop in the same row (so a greedy rake trips you; chance 0 / 3 / 7 / 11 / 16% per crop for rounds 1–5, scaled up toward the end), and squeezes where two of three rows are blocked (up to 10 / 18 / 26 / 35 / 45% of hazard rows near the end). One row is always open at any spot.
  - when rows are packed closer than the usual 3 m, each row gets proportionally fewer rocks/puddles, so hazards per metre stay the same as level 1
  - Checked with a simulated player limited to 6–10 taps/swipes per second: every round passes at levels 50, 100, 200, 500 and 1000 (level 1 round 5 is the hardest for slow players because its crops, and so stamina refills, are far apart)
  - stamina drain/sec = 3.0 + rd*0.4 (3.0 / 3.4 / 3.8 / 4.2 / 4.6 for rounds 1–5), the same on every level. All stamina numbers (drain, 1.6 per stroke, 2.5 per miss, +5 per crop, +15 golden carrot, +1 on a Perfect) never change with level, even at level 200,000.
  - clear bonus = [20,30,45,65,100][rd] × 0.25 (75% less) × (1 + L*0.15), then **3 coins less on a first clear** (never below 1): 2, 5, 8, 13, 22 on Level 1 (was 5, 8, 11, 16, 25). Replays pay 20% of the bonus before the −3 (rewards still grow 15% per level; this is not difficulty)
  - levels 1 and 2 are gentler for new players: 80% / 90% of the normal rock/puddle chance and golden carrots about 14% of crops instead of 6%
  - every field is laid out from a fixed seed (its global round index), so replaying a round always gives the same crops, hazards and positions
- 10 worlds cycle in this order (farms first, then wilder places; bright and dark alternate). Every world keeps the same road, rows, crops, hazards, fence line and rake; only scenery changes:
  1. Sunny Fields: green hills, round trees, hay bales
  2. Autumn Orchard: orange trees
  3. Rainy Meadow: rain, clouds, more puddles
  4. Tropical Beach: ocean horizon with waves, sand ground, palm trees, beach umbrellas, driftwood fence
  5. Moonlit Pasture: night, stars, moon
  6. Candy Kingdom: pink sky, cotton-candy hills, mint ground, lollipop trees, gumdrops, candy-cane fence
  7. Frozen Peaks: snowy mountain range, snowfall, white ground, snowy pine trees, snow-capped boulders
  8. Haunted Hollow: purple night, light fog, bare twisted trees, flickering jack-o'-lanterns, dark fence
  9. Alien Planet: purple sky, ringed planet and second moon, glowing rock spires, mushroom trees, crystals, glowing cyan fence
  10. Volcano Crater: red sky, erupting volcano with lava streams and smoke, falling ash and embers, charred trees, lava-cracked boulders
  Theme order and names do not affect crop counts or difficulty, which depend only on level and round number.
- There are exactly 10 level looks. After level 10 they repeat in the same order with the same look, and the name gets a Roman numeral for how many times that look has come up (level 11 = Sunny Fields II, level 12 = Autumn Orchard II, level 21 = Sunny Fields III, level 100 = Stormy Night X; the first time has no numeral). Every repeat also gets a dramatic twist on the look. Twists, in rotation order: night (dark sky, moon, stars, darkened ground), fog (very thick fog and a misty wash), storm (heavy rain, dark sky, more puddles), dusk (purple-to-orange sky, low orange sun, darker ground), snow (snowfall, white ground, snowy trees), lightning (a soft bolt and faint sky glow at most once every 8 s, easing in and out over about 1.2 s; no full-screen flash, and none at all when the device has Reduce Motion on, for photosensitive players). Each look only gets twists that suit it (no night/dusk on night worlds, no storm/snow on worlds that already have weather, no snow on Tropical Beach, Alien Planet or Volcano Crater, lightning only on night, rainy, Haunted Hollow or Volcano Crater). Twists stack: each repeat keeps the twists from the visit before and adds the next one (II has 1, III has 2, IV has 3, …) until the world has all of its twists at once; the next visit starts over with just one, and the cycle repeats forever. The starting twist is offset by world, so neighbouring levels look different. On repeats of worlds with round leafy trees, the trees also change colour like a new season (orange, pink, gold, red, teal, purple). The six fantasy worlds use their own repeat twists instead (no rain, fog or plain night); these change the sky, background and lighting:
- Photosensitivity: nothing in the game flashes the whole screen or flickers fast. Lightning is limited to a soft bolt and faint sky glow at most once every 8 s, easing in and out over about 1.2 s, and is off when the device has Reduce Motion on. Keep it that way in the app (WCAG and Apple guidance: no more than 3 flashes per second, avoid large bright flashes).
  - Tropical Beach: golden hour (huge glowing sun), sunset glow, glowing tide at night (bioluminescent waves), rainbow
  - Candy Kingdom: falling sprinkles, rainbow, candy night (purple sky, glowing lollipops), cotton-candy clouds
  - Frozen Peaks: aurora, pink alpenglow on the mountains, meteor shower, big ice moon
  - Haunted Hollow: blood moon, floating ghost wisps, eerie green glow, meteor shower
  - Alien Planet: aurora, eclipse with corona, nebula with ringed planet, twin suns, meteor shower, bioluminescent glow
  - Volcano Crater: eruption (lava bombs and a lava fountain), blood moon, obsidian (purple lava), lava rivers beside the road, meteor shower, ember glow
  They stack the same way (one more each visit, then start over). Twists change only the look and the rock/puddle mix, never crop counts or the hazard rate, while the level number keeps counting up forever (Level 11, Level 12, … Level 100, …). Difficulty and crop counts keep following the level number.
- Scenery: fences along the field, trees and side props (hay bales, umbrellas, gumdrops, boulders, jack-o'-lanterns, crystals depending on world), distance fog. No barn/house.

## Start screen
- Title, the Rake shop button, a smaller 📖 How to play button under it (see "How to play screen" below), the Continue button, then the level picker. The in-game hint at the bottom of the screen explains the controls on the first round.

## Reset
- The start screen has a small "↺ Reset to Level 1" button (tap twice to confirm). It sends level progress back to Level 1, Round 1 and drops any paused round; coins and owned rakes are kept. Rakes stay owned even if their unlock level hasn't been reached again.

## Level picker
- Shows ◀ Level N · world name ▶, then the 5 rounds. Each round has a small 16×16 pixel-art badge for the level: the level's sky and ground colours (including repeat-effect colours), a pixel icon for the world (sun, autumn tree, rain cloud, palm tree, crescent moon, lollipop, snowy mountain, jack-o'-lantern, alien, volcano), and tiny pixel hints of effects (stars, rain, snow, aurora, rainbow, meteors, sprinkles, fog). No road/runway in the badge.

## In-game menu
- A **☰ Menu** button sits top-right during play (Esc on keyboard). It pauses the run and offers Resume, Restart round, and Choose level (the level/round picker, where any unlocked level can be played). Leaving a round banks the coins earned so far. The game also auto-pauses when the player leaves the app or switches tabs. A paused round is saved, so after a reload the player is back on the pause menu and Resume continues from the same spot (same distance, crops, stamina and coins).

## Rake shop (coins)
| Rake | Cost | Unlocks at | Perk |
|---|---|---|---|
| Rusty Rake | free | start | starter, reach 2.4 |
| Steel Rake | 150 | Level 1 (start) | reach 2.9, stronger pull |
| Golden Rake | 450 | Level 3 | 1.25× on all coins earned in play (crops and round-clear bonuses; not ads or coin packs) |
| Pitchfork | 1,000 | Level 5 | a rock you haven't raked only trips you in the last stretch of the Perfect band (about the 0.12 m nearest you) (the stretch nearest you), so you can rake it anywhere before that; raking a rock anywhere from 4.0 m ahead (its 2.7 m reach + 1.3 m extra for rocks) down to 0.6 m smashes it, so you can break it before it gets to the Perfect band (no CLANG, and it can't trip you after; it smashes the closer of a rock or a crop); 30% chance of 1 coin per smash; running over a rock you didn't rake still trips you; no coin multiplier |
| Diamond Rake | 4,000 | Level 7 | goes straight through puddles (no slowdown); 40% chance each crop counts double toward the goal; 1.5× coins |

Every player starts with only the Rusty Rake. The others unlock by level, then cost coins: Steel from the start (Level 1), Golden from Level 3, Pitchfork from Level 5, Diamond from Level 7 ("reached" = cleared every round of the level before). Locked rakes show their price in red on the button (can't be bought yet) with "Unlocks at Level N" underneath the description. Rakes already owned always stay usable. In the shop, a rake you can't afford yet shows its price in clear red text on a pale red button (not faded), so the player can see how many coins they need.

## Monetization
- Revive: when you run out of stamina you're always offered one chance to keep going per round: watch an ad, or spend 75 coins. No revive when failing at the gate.
- Finish ad: if you reach the finish gate with at least 85% of the crops needed (but not all), a "📺 Watch ad to finish" button unlocks the next round anyway. No clear bonus, and a saved 2× bonus is not used up; coins raked that round are kept. Below 85% there is no finish ad. Limited to 3 per day (device's local date, saved as `finishAds`/`finishDay`); the button shows which one it is, e.g. "(1 of 3 today)", "(2 of 3 today)", and after 3 it is greyed out: "3 of 3 finish ads used today".
- Coin finish: if you reach the finish gate with at least 90% of the crops needed (but not all), a "Finish for 100 🪙" button (`COIN_FINISH_COST = 100`, `COIN_FINISH_SHARE = 0.9`) clears the round for 100 coins, as an alternative to the finish ad. Works like the finish ad (next round unlocks, no clear bonus, a saved 2× bonus is not used up, coins raked that round are kept) but has no daily limit. Coins earned that round are banked first, so they count toward the 100. Greyed out (red) if you can't afford it; it updates if you buy coins in the shop from that screen. Between 85% and 90% only the ad is offered.
- After clearing a round: watch an ad → 2× clear bonus on the **next** round cleared (carries over until used).
- Shop: watch an ad for +10 coins (1-minute cooldown).
- **Banner ad (pause, round-cleared and out-of-stamina screens only)**: a standard 320×50 banner, centred and touching the bottom edge, shows only on the pause menu, the round-cleared screen and the "Out of stamina!" screen (not on "Not enough crops!" at the gate), never while playing (nothing covers the field during a round). The placeholder has no border or frame (a faint see-through box marked "Ad"). Menu cards leave room above it so it never covers a button. `Platform.showBanner()` / `Platform.hideBanner()` are called when it appears and goes; in the app, show the ad SDK's banner there. Hidden for players with No ads.
- **Forced ad every 4 rounds cleared** (`FORCED_AD_EVERY = 4`, an interstitial, not rewarded): after every 4th round you clear, leaving the round-cleared screen with Next round / Next level or All levels plays an ad first (a 2-second countdown in the prototype), then continues. The count is saved (`winsSinceAd`) and includes replays and finish-ad / coin-finish clears.
  - Never shown to players who have bought any coin pack (`save.paid`) or have No ads.
  - Skipped that one time if the player chose to watch a rewarded ad (2× bonus, finish ad, revive, free coins) since the last forced ad was due (`adSinceForced`); the count still resets.
  - If no ad can be shown (no fill, offline), the game just continues. `Platform.showInterstitial(onDone)`: in the app, a real interstitial from the ad SDK (call onDone when it closes or fails).
- **No ads for a month, $0.99**: a small red "🚫 No ads" button on the home screen, in the same row as How to play and Sound on (all three fit on one line on every current iPhone, 375 px and wider), and in the pause menu beside the Sound button (no line of its own). Tapping it opens a small offer card: "No ads — No ads for 1 month: no banner and no ad between rounds", "$0.99 · 1 month no ads" and "Not now". Buying it removes the banner ad and the forced ad every 4 rounds for 30 days (saved as `noAdsUntil`, a date; the banner goes away right away). The button then turns green, "✓ No ads"; tapping it shows a note with the date it runs out. When it runs out the banner and the red button come back. Ads you choose to watch for rewards (2× bonus, finish ad, revive, free coins) stay available, since they give you something. `Platform.buyNoAds(onSuccess)` (product `noads_1month`): in the app, a StoreKit 1-month subscription; call onSuccess(expiry date) only after Apple confirms it. Apple requires a "Restore purchases" button and the subscription terms (price, length, auto-renew, links to privacy policy and terms) shown near the buy button.
- Coin packs (Apple in-app purchase required on iOS): 100 for $0.99, 700 for $4.99, 1,500 for $8.99, 4,000 for $18.99.
- No ad available: `Platform.showRewardedAd(onReward, onFail)`. Call onFail when the ad network has nothing to show, is still loading, errors, or the phone is offline; the game then shows "No ad available right now. Try again later." and gives nothing, but nothing is used up (the finish ad and revive stay offered, the 2× button can be tapped again, no daily finish ad is counted). If the player closes an ad early, call neither. Only one ad can run at a time. In the prototype, `Platform.simulateNoAd = true` (or being offline) tests this.
- All outside-world calls go through one `Platform` object in `index.html` (load, save, showRewardedAd, buyCoins). In the web prototype rewarded ads are a 3-second countdown and packs are free.

## Shipping checklist (App Store build)
- Replace `Platform.load/save` with on-device storage plus iCloud backup (e.g. NSUbiquitousKeyValueStore or CloudKit), so progress survives reinstalls and moves between devices.
- Replace `Platform.buyNoAds` with a StoreKit 1-month subscription (`noads_1month`, $0.99), add a Restore purchases button, and show the subscription terms next to it.
- Replace `Platform.showInterstitial` with a real interstitial ad from the same SDK.
- Fill `Platform.showBanner/hideBanner` with the SDK's 320×50 banner, placed in the space the game leaves at the bottom.
- Replace `Platform.showRewardedAd` with a real rewarded-video SDK (AdMob, AppLovin, …); only call the reward after the ad was actually watched. Add an App Tracking Transparency prompt if the SDK tracks.
- Replace `Platform.buyCoins` with StoreKit consumable products (coins_100 $0.99, coins_700 $4.99, coins_1500 $8.99, coins_4000 $18.99); only add coins after Apple confirms the purchase, and restore nothing (consumables).
- The test-mode buttons and the demo notes are already removed from the prototype.
- Remove the hidden owner shortcut (tap the title 5 times within 2 s to unlock levels 1–100,000).
- Remove the one-time owner gift in `index.html` (the `giftFD` block that adds the Pitchfork and Diamond Rake once).

## Save data
Coins, owned rakes, equipped rake, rounds cleared (global index = level*5 + round), pending 2× bonus flag, and `at` (the round to continue from). Prototype uses localStorage key `rakeRunner`; an in-progress round is kept under `rakeRunnerRun`.
- Leaving without closing the app (home swipe, app switcher, another tab) auto-pauses the round at its exact metre; coming back shows the pause menu and Resume continues from the same spot, crops, stamina and coins. Opening the level list from the pause menu also keeps the round at its metre ("Resume ▶" on that round).
- Fully closing the app keeps progress too: a round in progress is autosaved every 2 s (and on leaving or pausing), and when the app opens again it comes back on the pause menu at the same metre, crops, stamina and coins. Resume continues from there.
- After clearing a round, `at` moves to the next round. The start screen's big "▶ Continue · Level N · Round R" button (or Enter) picks up there, and the level picker opens on that level.
- A round in progress shows how far you got: the pause menu reads "Level N (world) · Round R · 20 / 105 m", the level list shows that round with a progress bar, "20 / 105 m · 1 crop" and "Resume ▶" (tapping it resumes), and Continue reads "▶ Continue · Level N · Round R · 20 m". Leaving to the level list from the pause menu keeps the round saved (coins earned so far are banked).
- Only failing (out of stamina, or reaching the gate without enough crops) restarts a round; even then `at` stays on that round so Continue retries it.


## How to play screen
Home screen: the big **Rake shop** button with a smaller **📖 How to play** button under it. How to play opens a scrolling rules card (moving, stamina, Perfect hits, Perfect streak and the x2 coin badge, rocks and puddles, the rakes, revive / finish ad / autosave) with a "Got it" button at the bottom and a yellow ◀ back arrow at the top left beside the title (the title bar stays at the top while you scroll), both back to the home screen. Keep its numbers in sync when rules change.


## Tap accuracy
- A rake is judged at the moment your finger touches down, not when it lifts (for a quick tap under 0.3 s in the same row), so at speed the crop you tapped on still counts.
- While a finger is down, a crop that just went past isn't counted as missed yet (up to 2 m behind), so the tap in progress can still rake it.
- Each finger is tracked separately: overlapping taps with two fingers each rake.
- Only a clear sideways swipe (30 px or more, and mostly sideways) changes rows; a tap that drifts a little still rakes.


## Crops and rocks
- A crop never spawns right in front of a rock: there is never a rock in the same row on the very next row ahead of a crop, so you can always rake it without running into the rock. One empty row between them is fine.
- When the layout would put one there, the crop moves to a free row in its own row; if none is free the rock moves aside (or, if nowhere is free, is dropped).
- The old "trap rocks" (a rock placed just behind a crop) are gone.


## Sound effects
All sounds are generated in code (Web Audio, the `SFX` object in index.html); there are no sound files. Audio starts on the first tap (phones require a tap first). A **🔊 Sound on / 🔇 Sound off** button sits next to How to play on the home screen and in the pause menu; the choice is saved (`save.mute`).

| Event | Sound |
|---|---|
| Every rake stroke | short dirt scrape |
| Rake on empty ground | duller scrape |
| Crop raked off-center | soft pop |
| Perfect | chime that climbs a note with each Perfect in the streak |
| Streak reaches 5 (coins x2) | quick 4-note jingle |
| Coins earned | coin ding (one per coin, up to 4) |
| Golden carrot | sparkle and a speed whoosh |
| Double crop (Diamond) | second pop |
| CLANG (raking a rock) | metallic clang |
| Pitchfork smashing a rock | rock crunch |
| Tripping on a rock | thud, then a falling 3-note "coins lost" when coins are taken |
| Puddle splash / Diamond splash-through | big splash / light splash |
| Stamina under 20 | slow heartbeat |
| Round cleared / level cleared (round 5) | short fanfare / bigger fanfare |
| Out of stamina / short of crops at the gate | sad falling notes / buzzer |
| Revive | rising power-up |
| New level banner | whoosh and rising notes |
| Lightning (storm worlds) | soft rolling thunder with each strike |
| Buying a rake or coin pack | cash-register ding |
| Can't afford / no ad available | low error buzz |
| Menu buttons | soft click |


## Performance at very high levels
- Fields keep growing forever (Level 100,000 has about 157,000 crops), so a round is laid out once from its seed and objects only become "live" (checked and drawn each frame) when they are within 90 m ahead. Earlier the layout step got slower and slower with field size and froze the game when tapping a round at very high levels.
- A paused round only saves what is in view plus how far through the field it is; on resume the field is laid out again from its seed, so the saved data stays a few KB at any level.
- Measured: starting a round takes under 1 ms at Level 100, about 0.2 s at Level 100,000, and the game holds 60 fps at any level.


## Fonts
- The two fonts, **Lilita One** (titles and buttons) and **Nunito** (text, one variable-weight file), are packed into `index.html` as embedded WOFF2 (latin and latin-ext characters, about 115 KB in total), so the game never downloads anything from Google Fonts or anywhere else. This is needed for YouTube Playables and makes the game work offline.
- Both fonts are under the SIL Open Font License 1.1, which allows embedding them in games, including paid apps. The licence texts are in `fonts/OFL-LilitaOne.txt` and `fonts/OFL-Nunito.txt`; keep them with the game (for example in the app's credits or licences screen).
