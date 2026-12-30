# BLOOD SUGAR: progress

Rules: plan first, one feature at a time, the game runs at every step, every feature is reported with its tests as pass or fail.

| Step | Feature | State |
|---|---|---|
| 1 | 10. Reload, aim, lean | **Done in 23.5** |
| 2 | 9. Sprint, slide, dash | Slide is in since 23.2. Dash: plan next |
| 3 | 11. A second fire on every weapon | Waiting |
| 4 | 1. Toolkit for scripted moments, no cutscenes | Waiting |
| 5 | 2. One level flows into the next | Waiting |
| 6 | 5. Every enemy has its own way of behaving | Waiting |
| 7 | 13. Enemies talk and work as squads | Waiting |
| 8 | 14. Things that break, things to use, blood | Waiting |
| 9 | Levels 2 to 19 rebuilt, with 3, 4, 6, 7, 8 and 15 | Waiting |
| 10 | 12. Salvage, upgrades, kits | Waiting |
| 11 | 16. Mutators | Waiting |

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
