# Update log

What changed in each version of the FRSim Rebuilt Bot, newest first.

To install any version (including older ones, to go back), use the links in the
[README](README.md#going-back-to-an-earlier-version). What the bot has learned stays in your browser when you switch.

---

## 2.3.0 — 1 December 2026

**Defense** (multiplayer)
- Every robot now plays bump defense when it defends, except MadTown 1323, which still blocks shots with its
  blocker. Before, the others shadowed and shoved shooters.
- It covers whichever way out the opponent is actually using: when they shoot from (or come through) a trench it
  goes to that trench instead of sitting on the bump.
- It waits on the flat floor at the foot of the bump or just outside the trench mouth, not up on the ramp, and its
  intake stays folded in the whole time it defends (a lowered intake was catching on the bump). A robot too tall for
  the trench only takes opponents on at the trench mouth, never underneath the roof.
- Tested bot against bot in a private room: guarding bumps and trenches, switching to the trench the opponent used.

**Turrets shooting in their own zone**
- From a distance with the intake pointing at the hub, the shots were hitting the robot's own intake. It now holds
  fire and turns the intake sideways first. (Measured: 4414 made about half its long shots with the intake at the
  hub, against about 70% with it sideways.)
- Fixed my 2.2.4 change that slowly turned turrets' intake toward the neutral zone while a volley was going (that
  pointed it at the hub). Now they hold their heading unless the intake is pointing at the hub, and they only run
  the intake on the way out when it's clear of the shots.

**Trench wedges**
- Robots whose net-topped hopper gets too tall for the trench when full (4414 and others) could get stuck under a
  trench roof for the rest of the match after filling up inside it. They now only collect down a trench lane what
  keeps them under the roof, and if one does get wedged, it drops some fuel with the outtake until it fits and
  drives out.

## 2.2.9 — 1 December 2026

New **Difficulty** setting at the top of the panel's Options tab: **Rookie**, **Amateur**, **Pro** and **Max**.
Below Max a badge next to "Rebuilt Bot" shows the level.

- **Rookie:** about half speed, slow turns, a ~0.8 s pause before each new move, goes to shoot when half full,
  stops to shoot (turrets don't fire on the move), never passes, bumps only (no trenches).
- **Amateur:** about 60% speed, ~0.5 s pauses, goes to shoot at two-thirds full, stops to shoot, passes when its
  hub is off.
- **Pro:** 85% speed, short pauses, fires on the move, passes and clears piles; no fuel pushing.
- **Max:** the full bot, exactly as before (the default).

In testing: 4414 scored about 390 on Rookie, about 580 on Amateur and about 650 on Max; 2910 about 380 on Rookie
and about 600–640 on Max.

- Only Max matches teach the bot and count as your personal best (and can be posted to GitHub). The other levels
  keep their own best and their own points curve in the Graphs tab, and play the plan the bot already has.
- Changing the difficulty mid-match takes effect straight away, but that match then doesn't count for learning or
  a best.
- It never slows down in or near a trench or while it's getting itself unstuck (a slow robot could get wedged under
  a trench with a filling hopper).

## 2.2.8 — 1 December 2026

**Passing with dumpers** (every robot the game calls a dumper: 1678, 254, 1114, 1833, 2481, plus 5460)
- Only passes a full hopper. Before, it could pass at about half full; 1678 could also stop collecting early.
- On the way to the pass point the hopper comes down (1678's and 5460's lid no longer stays up), and the pass is a
  normal volley: it stands, intake off, and fires the whole load, pressing again if the feed stalls, before it goes
  back to collecting. Before, it kept intaking while passing and could get stuck there.
- Robots with a lid (1678, 5460) only learn how much their hopper holds while the lid is up, so a hopper can't be
  mistaken for full at half its real size.

**Piles against the other hub** (singleplayer)
- The bot was making those piles itself: driving through thick fuel faster than its intake can swallow, it shoved a
  wave of fuel ahead of it into the other hub and its bumps. It now drives through thick fuel at intake speed
  (the hopper fills just as fast), which cut that pile by about two-thirds in testing (about 20 balls instead of
  ~100 by the end of auto).
- When a pile does build up there, it sweeps sideways along the other hub and its bumps to clear it, and it looks
  at the biggest piles anywhere on the field, not just the ones nearby.

**Graphs**
- The points curve and recent matches go up to 1300 (about the top of the leaderboard), so you can see how close
  you are.

## 2.2.7 — 1 December 2026

New **Graphs** tab in the panel (hover or tap any graph for exact numbers):
- **Points curve:** your points through the match (blue) against your best match with that robot in that mode
  (orange), with a line under it telling you whether you're ahead or behind your best right now. The best match's
  curve is saved automatically whenever you set a new best (singleplayer). Matches before 2.2.7 have no curve,
  so the orange line appears after your next new best.
- **Hopper:** fuel aboard over the whole match — you can see each fill-and-fire cycle and how much of the time the
  hopper was full.
- **Fuel per volley:** how full the hopper was each time it started firing; hover a bar for how many it fired and
  how many went in.
- **Recent matches:** your last 15 scores with that robot (same mode), the latest highlighted, best and latest
  labelled.

After a match the graphs keep showing that match until the next one starts. No change to how the bot plays.

## 2.2.6 — 1 December 2026

- The panel's toggle switches are now buttons that light up when they're on: the **⏻ ON/OFF** button in the title
  bar glows green while the bot is driving, and the Options buttons (Copy the pros, Auto-replay, Try new ideas,
  Defense, Auto ready-up, Defense only, Bump defense) glow with a lit dot when on. Buttons press down when clicked.
- No change to how the bot plays.

## 2.2.5 — 1 December 2026

**Panel**
- New compact panel, about half the height. The on/off switch sits in the title bar. Below it is one strip with the
  clock, what the bot is doing, the hub, the score and the hopper.
- Everything else is in three tabs: **Match** (live stats), **Learn** (learn from the pros, learning chart, post high
  score) and **Options** (switches, export / import / reset).

**Turrets**
- Hold score down the whole time they're in range with fuel aboard, instead of pressing and releasing it.
- Fire on the move faster: up to each robot's own shoot-on-the-move speed from the game (1690 and 4414 drive at
  about 80–85% of top speed while firing, up from about 45%). Robots the game slows down while score is held
  (118, 971, 2056) push the keys further to make up for it.
- Hold their heading while firing or passing and only turn when the intake is well off course. Every swing of the
  chassis made the turret chase its aim and the feeder (the dye rotor) stop and start.
- Far fewer false jams: the bot now watches fuel actually leaving and coming in. Firing while collecting keeps the
  hopper count flat, which used to look like a jam.
- Cleaning their own zone with the hub on, they keep sweeping and firing until the hopper is nearly full, instead
  of stopping for a standing volley every few balls. When the fuel is lined up along the back wall, they take one
  fast run down the wall.

**Fixes**
- If you picked a different robot (or alliance) after opening Singleplayer, the match was played with the first
  robot's plan and learned under that robot. It now uses the robot you picked.

## 2.2.4 — 30 November 2026

- New panel look with live match stats: fuel scored, accuracy (the bot's own shots that went in), points per
  minute, average load per volley, volleys and passes. Also a bar showing where the time went (collecting, driving,
  shooting, passing, waiting) and a session line (matches, best, average of the last 10).
- Shoots from at least about 2.3 m out: close-up shots bumped into each other and missed.
- While a volley is going it slowly rolls and turns toward the neutral zone, so it's ready to head out when the
  hopper is empty.
- No more trips back to the hub with only a few balls.

## 2.2.3 — 27 November 2026

- Hub on: fires the whole load before going for more. It only leaves early with a stuck ball if a big pile is
  waiting nearby.
- Auto: turrets come back full too (4414 does two near-full swipes).
- Better return timing: arrives just before its shift starts firing instead of sitting at its spot for seconds.
- Fuel pushing (teleop): with a full hopper and time to spare while the hub is off, it pushes loose fuel against the
  side wall in front of its trench, then sweeps that strip up later with one run down the trench lane.
- Copy the pros (1:1): skips a pro's firing stop when there's nothing to fire, and steers toward fuel near their
  path.

## 2.2.2 — 27 November 2026

- Slows down while firing at the hub on the move, so the shots land.
- Turret auto: each volley is counted once (it used to head for the depot after one swipe), and it leaves the depot
  once the depot is empty.

## 2.2.1 — 27 November 2026

- Back to 2.1.4's play: the 2.2.0 record experiments are taken out again. (2.2.0 is still available to install.)

## 2.2.0 — 27 November 2026 (experimental)

- Bigger loads: goes in when the hopper is full or topping up stops paying off.
- Hub off: drops full loads in one pile beside its shooting spot, then sweeps and shoots it when the hub comes on.

## 2.1.4 — 27 November 2026

- A match the bot drove (even part of) is never posted to the leaderboard, and its replay isn't uploaded. Matches
  you drive with the bot off post as normal.
- Every version is kept in `versions/` with one-click install links in the README.

## 2.1.3 — 27 November 2026

- 5460 plays as a dumper: comes back full, stops at the hub and dumps. Its turret is only used to aim.

## 2.1.2 — 27 November 2026

- Expandable hoppers (1678 and 5460): the lid goes up while collecting (5460 holds 69) and comes down before
  shooting. The bot keeps to the bump while the lid is up.
- Learns how much each hopper really holds, so a full hopper is no longer mistaken for an intake jam.

## 2.1.1 — 27 November 2026

- Copy the pros (1:1) follows the pro's path by progress instead of the clock. It stands and fires where they did.

## 2.1.0 — 27 November 2026

- Turning that works with the game's turn ramp (no more spinning past the heading).
- Auto: dumpers come back full; turrets do two swipes, then shoot on the move to the depot. Singleplayer uses the
  whole centre pile.
- Teleop: tops up only while it pays off; plans its last runs to fit before the buzzer.
- Collects behind the other hub and down the trench lanes in singleplayer; slides along the back wall; keeps clear
  of the tower.
- Reads robot types from the game: expandable hoppers, dumpers, and turrets with a limited swing (971, 118, 5460).
- Copy the pros (1:1) replays the best learned run.
- Fixes: volleys stopping early, false "intake jammed", sitting on fuel it can't pick up.

## 2.0.1 — 26 November 2026

- Detects Ranked from the game itself and switches off. (The on-screen text check could miss ranked matches.)

## 2.0.0 — 26 November 2026

- Collects like the pros: straight runs through the fuel at full speed, chosen by fuel per second.
- Shoots from just inside its zone where it crosses in, aims on the way, brakes on arrival.
- "Learn from the pros" box: Leaderboard, Upload replays, Saved.
- "Post high score to GitHub" button.
- 2910, 1690, 118, 1323, 1360, 5000, 1678 and 5460 go under the trench even when full.

## 1.9.0 — 26 November 2026

- First version on GitHub: drives your robot, learns per robot and per robot type, learns from leaderboard replays,
  and switches itself off in Ranked.
