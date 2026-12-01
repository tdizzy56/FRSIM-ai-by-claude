# FRSim Rebuilt Bot

A [Violentmonkey](https://violentmonkey.github.io/) userscript that drives your robot in
[FRSim Rebuilt](https://rebuilt.frsim.com/), learns from every match, and can learn from the
leaderboard's best players.

**What's new:** see the [update log](CHANGELOG.md) for what changed in each version.

## Install

1. Install Violentmonkey in your browser.
2. Open [`frsim-rebuilt-bot.user.js`](frsim-rebuilt-bot.user.js), click **Raw**, and let Violentmonkey install it
   (or create a new script in Violentmonkey and paste the file in). Keep only one copy turned on.
3. Reload rebuilt.frsim.com, start a match, and press <kbd>`</kbd> (backquote) or press the **⏻ ON/OFF** button in the panel's title bar (it lights up green when the bot is driving).

Keep the game tab visible while it plays — browsers slow down scripts in background tabs.

## What it does

**Collects like the top players**
- Drives straight runs through the fuel flat out with the intake leading, picking the run that gets the most fuel per
  second (counting the drive back to shoot), instead of creeping from pile to pile.
- Tops up only while that beats the rate of the current cycle; every volley's stop-aim-spin-up time is counted.
- Shoots from just inside its zone where it crosses in (behind the bump or at the trench exit), turns toward the hub
  on the way in, and brakes instead of coasting past its spot.
- Singleplayer: collects anywhere on the field, including behind the other hub and down the trench lanes (robots that
  fit drive straight down the middle of the lane). Big piles anywhere on the field are considered, not just nearby ones.
- Doesn't bulldoze: in thick fuel it drives no faster than its intake can swallow (that fills the hopper just as
  fast), instead of shoving a wave of fuel into piles against the other hub and its bumps. When a pile does build up
  there, it sweeps sideways along the other hub and its bumps to clear it.
- Hub off: passes fuel into its own zone. Hub on: clears that stockpile with quick cycles, sliding along the back wall
  and shooting from wherever it picked the fuel up (in range), and still goes out when the neutral zone has more.
- Gives up on fuel it can't get (wedged against something) instead of sitting there; no false "intake jammed" from
  fuel already in its own hopper; a last ball that won't fire waits for the next load.
- Turns with the game's turn ramp in mind (holds the key, lets go early enough to coast onto the heading).

**Learns from the pros** (the *Learn from the pros* box on the panel)
- *Leaderboard* downloads the best shared runs for the robot you're driving (or robots of the same type) and studies
  them with the game's own replay reader.
- *Upload replays* (or drop `.frcreplay` files on the panel), or *Saved* for replays saved in this browser.
- *Copy the pros (1:1)* (singleplayer): replays the best learned run for your robot second by second — same path,
  same heading, shooting, passing and intaking when they did (mirrored if you're on the other alliance). Those matches
  don't change what the bot has learned for its own plan.
- Even with *Copy the pros (1:1)* off, it uses the pros' shooting spots and pickup runs (when there's fuel there now). A new
  lesson is tried for one match and kept only if it scores about as well as what the bot already had.

**High scores**
- *🏆 Post high score to GitHub* opens a ready-filled issue on this repo with your best score and robot; press Submit to
  post it (it uses your own GitHub login — the script never stores a GitHub token). The button lights up when you have
  a new best. [See posted scores](https://github.com/tdizzy56/FRSIM-ai-by-claude/issues?q=is%3Aissue+%22High+score%22+in%3Atitle).

**Learns by itself**
- A separate strategy for every robot and every robot type (how it aims, hopper size, dumper or not),
  per mode: solo, multiplayer, defense only, bump defense only.
- Judged by the game's real score. Each match it tries small changes and keeps what scores more.
- Saves the replay (pause menu → Save replay) when it beats its personal best.
- The panel shows *best match* (your highest score with that robot in that mode; it only changes on a new best) and
  *plan avg* (what the plan it's using has been scoring lately).

**Auto**
- Full loads only: picks the runs through the centre that fill the hopper in one pass, then shoots from just behind
  the bump. Dumpers do three full swipes.
- Turrets do two full swipes, then roll slowly to their depot shooting on the move and finish auto scooping the depot.
- Singleplayer uses the whole centre pile (across the middle too); multiplayer stays on its own half.

**Shifts**
- Hub on: goes where the fuel is (neutral zone first, its own zone in the last 5 s of a shift).
- Hub off: collects and passes (dumpers: a full hopper, then the hopper comes down and it stands and fires the whole
  load like a normal volley, intake off), then comes back full and in position just before it starts firing for its shift
  (no more sitting at its spot). With a full hopper and a few seconds to spare (teleop), it pushes loose fuel against
  the side wall in front of its trench, and later sweeps that strip up with one run down the trench lane.
- Hub on: fires the whole load before going for more (it only leaves early with a stuck ball if a big pile is waiting),
  and doesn't drive back to shoot just a few balls.
- Shoots from at least ~2.3 m out (close-up shots bump into each other and miss). While a volley is going it slowly
  rolls and turns toward the neutral zone, so it's already lined up to go out when the hopper empties.
- Fires ~2.5 s before its shift starts and keeps firing into the 3 s the hub still counts after it ends.
- Endgame: plans its last runs so the run, the drive back and the whole volley fit before the buzzer.

**Robots** (reads each robot's own setup from the game)
- Intake always faces the fuel; shoots only from inside its own alliance zone.
- Turrets never fire into their own intake: from a distance with the intake pointing at the hub they hold fire and
  turn it sideways first (and they don't swing round to point the intake at the hub while a volley is going).
- Robots whose net-topped hopper gets too tall for the trench when full (4414 and others) only collect down a trench
  lane what keeps them under the roof, and if one ever does get wedged under it, it drops some fuel to get out.
- Turrets shoot from anywhere in range and pass on the move. While they fire they drive as fast as the robot's own
  shoot-on-the-move rating allows (the game keeps full fire rate and leads the shots up to that speed), so robots
  like 1690 and 4414 barely slow down. They hold score down the whole time they're in range with fuel aboard, and
  hold their heading while they fire (turning only when the intake is well off the way they're going), because
  every swing makes the turret chase its aim and the feeder (the dye rotor) stop and start. They only call it a
  jam when fuel really stops leaving. The intake wiggles in and out to feed robots it helps.
- Turrets cleaning their own zone with the hub on keep the intake running and fire on the move, keep sweeping with
  fuel aboard (no stopping every few balls), and take one fast run down the back wall when that's where the fuel
  is. Every robot keeps just clear of the tower (no trips into its pocket). Turrets that can't spin all the way
  round (971, 118, 5460) turn the chassis to keep the hub in their swing.
- Dumpers (1833, 2481, and 5460) keep intaking except while shooting, come back full, and stop at the hub to dump.
  5460 has a turret and an expandable hopper but plays as a dumper: its turret is only used for aiming (and to
  jostle fuel into the shooter), never to shoot on the move.
- Expandable hoppers (1678, 5460): the lid goes up while collecting to hold more (5460 fills to 69 instead of the
  high 40s), it's bump-only while the lid is up, and the lid comes down before shooting, which feeds the shooter
  faster.
- Learns how much each hopper really holds, so a hopper that fills early is treated as full (and never as an
  "intake jam" that spits fuel back out).
- Trenches only when the robot fits under the roof. 2910, 1690, 118, 1323, 1360, 5000, 1678 and 5460 go under even when
  full with the hopper down; the intake and hopper are kept down near trenches.
- Wall, tower and depot cleaning, intake-jam recovery, pin detection, trench back-out.
- Uses the robot you pick on the menu for that match's plan and learning (before 2.2.5, changing robot after opening
  Singleplayer could file the match under the robot that was showing first).

**Difficulty** (Options tab)

| | Rookie | Amateur | Pro | Max |
| --- | --- | --- | --- | --- |
| Top speed | about half | about 60% | 85% | full |
| Turning | slow | slower | a bit slower | full |
| Pause before each new move | ~0.8 s | ~0.5 s | ~0.2 s | none |
| Goes to shoot at | half full | two-thirds full | its usual load | its usual load |
| Turrets fire on the move | no, stop to shoot | no, stop to shoot | yes | yes |
| Passing | no | yes | yes | yes |
| Trenches | no, bumps only | yes | yes | yes |
| Clears piles / pushes fuel | no | no | clears piles | both |

- Max is the full bot (the default). Only Max matches teach the bot, count as your personal best and can be posted
  to GitHub; every other level keeps its own best and its own points curve in the Graphs tab.
- Changing the difficulty mid-match takes effect right away, but that match then doesn't count for learning or a best.
- It never slows down in or near a trench, or while getting itself unstuck.

**Panel**
- Compact: the ON/OFF button sits in the title bar; below it the clock (a ring for the time left in the period),
  what it's doing, the hub, the score and the hopper. Everything else is in four tabs:
  - *Match*: live stats — fuel scored, accuracy (its own shots that reached the hub), points per minute, average load
    per volley, volleys, passes — a bar showing where the time went (collecting, driving, shooting, passing, waiting),
    a session line (matches played, best, average of the last 10) and points by period. After a match it keeps that
    match's stats.
  - *Graphs* (hover any graph for exact numbers):
    - *Points curve*: your points through the match against your best match with that robot, and whether you're
      ahead or behind it right now. The scale goes to 1300, about the top of the leaderboard.
    - *Hopper*: fuel aboard over the match (how fast it fills and empties, and how much of the time it's full).
    - *Fuel per volley*: how full the hopper was each time it started firing (hover for how many went in).
    - *Recent matches*: your last 15 scores with that robot, latest highlighted (also on a 1300 scale).
  - *Learn*: learn from the pros, the learning chart, what it has learned, post high score.
  - *Options*: the difficulty, buttons that light up when they're on (copy the pros, auto-replay, try new ideas,
    defense modes, auto ready-up) and export / import / reset.

**Multiplayer**
- Readies up by itself (never presses Start in a room).
- Fills its hopper, then plays defense while its hub is off. Every robot plays bump defense: it waits on the flat
  floor at the foot of the bump (not up on the ramp) or just outside the trench mouth, whichever way out the opponent
  is using (when they shoot from a trench it covers the trench, not the bump), and rams them back as they come
  through. Its intake stays folded in so it can't catch on the bump. MadTown 1323 instead blocks shots with its
  blocker (not against robots too tall to block). A robot that can't fit under a trench only takes them on at the
  mouth.
- *Defense only* and *Bump defense only* buttons. Backs off before pinning fouls and leaves climbers alone.

## Fair play

Use it in Singleplayer or in private rooms with friends who know a bot is playing.
The bot **switches itself off in Ranked**, and a match the bot drove (even part of) is **never posted to the
leaderboard** — the game's post is held back and its replay isn't uploaded. Your own matches with the bot off post as
normal. Use it in Singleplayer or private rooms.

## Going back to an earlier version

Every released version is kept in [`versions/`](versions). To switch, click its **install** link below and press
**Install** in Violentmonkey (it replaces the version you have; confirm if it says the one you're installing is older).
To come back to the newest, install [`frsim-rebuilt-bot.user.js`](frsim-rebuilt-bot.user.js) again. What the bot has
learned stays in your browser either way.

Full details for each version are in the [update log](CHANGELOG.md).

| Version | What it added | |
| --- | --- | --- |
| 2.3.0 | Bump defense for every robot but MadTown, covers trench shooters; turrets don't shoot into their own intake; no more trench wedges with a full net top | [install](https://github.com/tdizzy56/FRSIM-ai-by-claude/raw/main/versions/frsim-rebuilt-bot-v2.3.0.user.js) |
| 2.2.9 | Difficulty select: Rookie, Amateur, Pro, Max | [install](https://github.com/tdizzy56/FRSIM-ai-by-claude/raw/main/versions/frsim-rebuilt-bot-v2.2.9.user.js) |
| 2.2.8 | Dumpers pass full loads in a normal volley; no more bulldozing piles against the other hub (and it clears them); graphs scaled to 1300 | [install](https://github.com/tdizzy56/FRSIM-ai-by-claude/raw/main/versions/frsim-rebuilt-bot-v2.2.8.user.js) |
| 2.2.7 | Graphs tab: points curve against your best match, hopper, fuel per volley, recent matches | [install](https://github.com/tdizzy56/FRSIM-ai-by-claude/raw/main/versions/frsim-rebuilt-bot-v2.2.7.user.js) |
| 2.2.6 | Toggle switches replaced by buttons that light up when on | [install](https://github.com/tdizzy56/FRSIM-ai-by-claude/raw/main/versions/frsim-rebuilt-bot-v2.2.6.user.js) |
| 2.2.5 | Compact tabbed panel; turrets hold score steady, fire on the move at their own shoot-on-the-move speed, keep a steady heading while firing, fewer false jams, faster back-wall cleaning; learns under the robot you picked | [install](https://github.com/tdizzy56/FRSIM-ai-by-claude/raw/main/versions/frsim-rebuilt-bot-v2.2.5.user.js) |
| 2.2.4 | New panel with live match stats; shoots from further out; creeps toward the neutral zone while firing; no small-load trips | [install](https://github.com/tdizzy56/FRSIM-ai-by-claude/raw/main/versions/frsim-rebuilt-bot-v2.2.4.user.js) |
| 2.2.3 | Empties the hopper before leaving the hub; turrets two full swipes in auto; fuel pushing; better return timing; 1:1 copy fixes | [install](https://github.com/tdizzy56/FRSIM-ai-by-claude/raw/main/versions/frsim-rebuilt-bot-v2.2.3.user.js) |
| 2.2.2 | Slows down while firing on the move; turret auto: two swipes before the depot, leaves it when empty | [install](https://github.com/tdizzy56/FRSIM-ai-by-claude/raw/main/versions/frsim-rebuilt-bot-v2.2.2.user.js) |
| 2.2.1 | Same play as 2.1.4 (the record experiments are taken out again) | [install](https://github.com/tdizzy56/FRSIM-ai-by-claude/raw/main/versions/frsim-rebuilt-bot-v2.2.1.user.js) |
| 2.2.0 | Experimental: bigger loads, builds a pile while the hub is off | [install](https://github.com/tdizzy56/FRSIM-ai-by-claude/raw/main/versions/frsim-rebuilt-bot-v2.2.0.user.js) |
| 2.1.4 | Leaderboard guard: bot-driven matches are never posted | [install](https://github.com/tdizzy56/FRSIM-ai-by-claude/raw/main/versions/frsim-rebuilt-bot-v2.1.4.user.js) |
| 2.1.3 | 5460 plays as a dumper | [install](https://github.com/tdizzy56/FRSIM-ai-by-claude/raw/main/versions/frsim-rebuilt-bot-v2.1.3.user.js) |
| 2.1.2 | Expandable hoppers (1678, 5460), real hopper capacity | [install](https://github.com/tdizzy56/FRSIM-ai-by-claude/raw/main/versions/frsim-rebuilt-bot-v2.1.2.user.js) |
| 2.1.1 | Copy the pros 1:1 follows by progress | [install](https://github.com/tdizzy56/FRSIM-ai-by-claude/raw/main/versions/frsim-rebuilt-bot-v2.1.1.user.js) |
| 2.1.0 | Smarter auto, turning, stockpiles, robot types | [install](https://github.com/tdizzy56/FRSIM-ai-by-claude/raw/main/versions/frsim-rebuilt-bot-v2.1.0.user.js) |
| 2.0.1 | Ranked detection from the game | [install](https://github.com/tdizzy56/FRSIM-ai-by-claude/raw/main/versions/frsim-rebuilt-bot-v2.0.1.user.js) |
| 2.0.0 | Straight-run collecting, post high score | [install](https://github.com/tdizzy56/FRSIM-ai-by-claude/raw/main/versions/frsim-rebuilt-bot-v2.0.0.user.js) |
| 1.9.0 | First GitHub version | [install](https://github.com/tdizzy56/FRSIM-ai-by-claude/raw/main/versions/frsim-rebuilt-bot-v1.9.0.user.js) |

## How it hooks into the game

The game is a Next.js/Turbopack app. The script wraps the module loader (or, if it loads late, borrows the
loader's module cache) to read the live match state — robots, fuel, hubs, score, phase — and drives with the
same keys a person uses. Learning is stored in your browser's `localStorage`; the panel can export/import it.

Built with [Claude Code](https://claude.com/claude-code).
