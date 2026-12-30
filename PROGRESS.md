# BLOOD SUGAR: progress

Rules: plan first, one feature at a time, the game runs at every step, every feature is reported with its tests as pass or fail.

| Step | Feature | State |
|---|---|---|
| 1 | 10. Reload, aim, lean | **Done in 23.5** |
| 2 | 9. Sprint, slide, dash | **Done in 23.6** |
| 3 | Levels 2 to 19 rebuilt, with 3, 4, 6, 7, 8 and 15 | Next: plan first. Moved to the front on 30 December |
| 4 | 11. A second fire on every weapon | Waiting |
| 5 | 1. Toolkit for scripted moments, no cutscenes | Waiting |
| 6 | 2. One level flows into the next | Waiting |
| 7 | 5. Every enemy has its own way of behaving | Waiting |
| 8 | 13. Enemies talk and work as squads | Waiting |
| 9 | 14. Things that break, things to use, blood | Waiting |
| 10 | 12. Salvage, upgrades, kits | Waiting |
| 11 | 16. Mutators | Waiting |

## 23.6, 30 December 2026

### Feature 9: sprint, slide, dash

Left Alt dashes, or the left stick button while sprinting or in the air.

| Test | Result | Measured |
|---|---|---|
| The dash is short and quick | PASS | 5.4 m in 0.22 s, the same in all three directions tried. Ready again after 1.20 s. A wall stops it |
| Once in each jump | PASS | A running jump goes 9.4 m, with a dash 14.4 m. A second dash in the air does nothing |
| The view widens with speed | PASS | 66 degrees walking, 72 sprinting, 81 dashing |
| Slides fit where crouching does not | PASS | Gate 0.92 m off the ground: crouching is stopped, a slide gets under it |
| Nothing leaves you stuck crouched | PASS | 120 mixes of ten moves, a slide that ends under something long, dying in a dash: always stands up again |
| It follows the reload rule | PASS | A dash stops a reload, the rounds in the gun stay as they were |
| Controller, and friends | PASS | Left stick button and Left Alt both work, friends see the dash, 29 of 29 two-player checks |

Picture: [the first low gate, in the dunes jump park](evidence/23.6-sliding-under.jpg)

Not tested: a real controller, a real Steam Deck, a real Windows PC, and playing over the internet.

### Also in 23.6
- Enemies used to shoot over the head of anybody crouching. They now aim lower at somebody who is low.

## 23.5, 30 December 2026

### Feature 10: reload, aim, lean

| Test | Result | Measured |
|---|---|---|
| Every gun takes its own time to load | PASS | Nine guns, all within 0.02 s of the table |
| One interrupt rule | PASS | 180 reloads stopped by shooting, sprinting, changing weapons or a juice, at five moments each. No round lost or gained. Dashing is not in the game yet |
| Aimed shots land closer together | PASS | 200 shots at 15 m: needler 39 %, rotary cannon 39 %, shotgun 43 % of the width from the hip |
| Aiming slows you to 55 % | PASS | 8.00 m/s and 4.40 m/s |
| Leaning protects you | PASS | Three troopers, 60 s: 160 hits in the open, 26 leaning, 0 behind the wall |
| Nothing sticks | PASS | 40 mixes of all buttons, getting into a truck, dying, changing level |
| Two players, and a controller | PASS | 29 of 29 two-player checks, 13 of 13 controller checks |

Picture: [all nine guns being loaded](evidence/23.5-reloading.jpg)

Not tested: a real controller, a real Steam Deck, a real Windows PC, and playing over the internet.

### Also in 23.5
- Enemies that arrive during play start out of every player's sight (levels 1, 4, 7 and 12: none in view).
- New sounds for house doors, sliding doors, car doors and locks.
- Blood, bullet holes and scorch marks are cut off where the surface ends (2,208 big splashes on four levels: none left hanging) and move along with doors.
- Computer players load the same magazines and step out of sight to do it.
