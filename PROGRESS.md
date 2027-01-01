# BLOOD SUGAR: progress

Rules: plan first, one feature at a time, the game runs at every step, every feature is reported with its tests as pass or fail.

| Step | Feature | State |
|---|---|---|
| 1 | 10. Reload, aim, lean | **Done in 23.5** |
| 2 | 9. Sprint, slide, dash | **Done in 23.6** |
| 3 | Levels 2 to 19 rebuilt, with 3, 4, 6, 7, 8 and 15 | **Level 2 done in 24.1, levels 3 to 5 done in 24.2, with stacked floors. Doors, hand controls and a story in every room of 2 to 5 in 24.3. Levels 6 to 9 done in 24.4. Levels 10 to 12 done in 24.5. Levels 13 to 15 done in 24.6. Levels 16 to 19 done in 24.7, so all of 2 to 19 are done** |
| 4 | 11. A second fire on every weapon ([plan](https://claude.ai/artifact/Hr7qEq8F6RECkHijs1DUPu)) | **Done in 25.0** |
| | A new opening for level 1 ([plan](https://claude.ai/artifact/KchP2Vy6E169KQomjWYrNx), tab "The opening") | **First seven scenes done in 24.8, the seed plant in 24.9, the mayor in 26.0** |
| 5 | 1. Toolkit for scripted moments, no cutscenes | **Done in 26.0** |
| 6 | 2. One level flows into the next | **Done in 26.0** |
| 7 | 5. Every enemy has its own way of behaving | **Done in 26.0** |
| 8 | 13. Enemies talk and work as squads | **Done in 26.0** |
| 9 | 14. Things that break, things to use, blood | **Done in 26.0** |
| 10 | 12. Salvage, upgrades, kits | **Done in 26.0** |
| 11 | 16. Mutators | **Done in 26.0** |
| | The 14 signature puzzles, one in each level from 6 to 19 ([plan](https://claude.ai/artifact/6kArGKd9kDEJmh8XuLcwiR)) | **Done in 26.0** |
| | A second puzzle in each level from 6 to 19 | **Done in 26.1** |
| | Elevators between levels 2 to 5 | **Done in 26.1** |
| | A realistic look, level 1 (the old look stays in the options) | **Level 1 done in 26.2, all 20 levels in 26.4** |
| | One story through all 20 levels, the walk home and the last scene ([text](https://claude.ai/artifact/KchP2Vy6E169KQomjWYrNx)) | **Done in 26.0** |

## 26.4, 1 January 2027

### No more invisible walls, the realistic look everywhere, and a different fight with every boss

| What | What was checked | Result |
|---|---|---|
| The invisible wall in level 15 | The field ended at the edge of the map with nothing drawn there. Now sandbags and barbed wire along every edge. Also fixed there: a floating tank, a hill running through the ruined house, unseen posts in the church. [Pictures](evidence/26.4-edges.jpg) | PASS |
| Invisible walls in all 20 levels | A new check stands on every half metre of every level, 2 million spots in the village alone, and reports where something stops you that is not drawn. Open edges got fences, rocks, walls or sandbags, and blocks that were bigger than their thing now fit it. What is left are spots of half a metre or so beside things you can see | PASS |
| The seed plant, level 1 | The grain bins at the back had one big unseen block around their legs. Gone, and so is a black line across the snow | PASS |
| Bright strip along the ceiling of shops | Gone in the two shops where it showed | PASS |
| Flicker in the town | Measured in nine parts. What is left is between surfaces with the same picture, or a few millimetres of pavement | PASS with a remark |
| Realistic look, levels 2 to 20 | Every room looked at. OPTIONS, DISPLAY, GRAPHICS switches back to the classic look for all levels. [Pictures](evidence/26.4-realistic.jpg) | PASS |
| Ordinary enemies | All 56 kinds walk, stagger and fall with weight. Two players see the same moves | PASS |
| Boss fights | Every boss is beaten in its own way, and "stun him with something in the room, then shoot" is gone. A test player fought all 19. Once in 8 fights it did not get the chief in level 2 down in 200 seconds. [Pictures](evidence/26.4-boss-fights.jpg) | PASS with a remark |
| The bull in level 8 | He could run through his own fence and the fight never ended. 4 fights of 4 end now | PASS |
| Every level can be finished | A test player walks levels 2 to 19 from start to exit, with everything together | PASS |
| Two players | The opening, reviving, going back to the save, enemy moves, and the bosses of levels 8 and 15 | PASS |
| Something happens every 20 seconds of walking | Longer in level 7 (20.7 s), level 11 (26.1 s) and level 17 (23.6 s), as before | FAIL in those three |
| Not tested | A real graphics card, Windows, a Steam Deck, a real controller, a game over the internet | |

## 26.3, 1 January 2027

### Bosses that move, things of their own time, less lag in co-op, and a search of every map

| What | What was checked | Result |
|---|---|---|
| Boss movement | All 22 bosses wind up, lean, recover, limp and fall, each in its own way. All bosses with a trick beaten again in test fights. [Before and after](evidence/26.3-bosses.jpg) | PASS |
| The T. rex in level 6 | It sometimes stood still and never roared again, so it could not be beaten. 24 fights out of 24 now end | PASS |
| Save points and pickups, levels 6 to 19 | Each period has its own, and they still do what they did. [Pictures](evidence/26.3-save-points.jpg) | PASS |
| Co-op lag | Two games on one machine with imitated Wi-Fi. Friends were shown 259 to 263 ms behind and are now 72 to 78 ms behind, enemies 60 ms. Unevenness of movement went from up to 44 % to 1 %. From a shot to the enemy falling: 113 ms, now 64 ms | PASS |
| Slime pit in level 3 | You could look through its sides into the room below. The same in levels 4, 5 and 11. Closed. [Picture](evidence/26.3-slime-pit.jpg) | PASS |
| Every map searched | A camera stood in every room of levels 2 to 19, in all 251 buildings and all over the town: about 4,000 pictures looked at, and two measurements, one for surfaces you can see through and one for surfaces that flicker | PASS with a remark |
| Found and fixed in levels 2 to 19 | Cliffs and walls without a back (6 to 17), a missing wall in Berlin, a palm through the fort floor, a pillar and a booth that came through a wall, light lines in round lids, a flat patch in the sky, broken stripes in the mall | PASS |
| Found and fixed in the town | Branches growing through house walls (164 trees moved a little), lines of sunlight across floors, doorways without a frame, wallpaper flickering with the siding, a see-through porch at the curling club, mirrored writing on the fire engine, sidewalks flickering with driveways, square patches in the snow. [Before and after](evidence/26.3-town.jpg) | PASS |
| Every level can be finished | A test player walks levels 3 to 19 from start to exit | PASS |
| Something happens every 20 seconds of walking | Longer in level 7 (20.7 s), level 11 (26.0 s) and level 17 (23.5 s), as before | FAIL in those three |

Remark: in a few big shops and barns a thin strip along the top of one wall is a little too bright when the sun is low. In the village, one part (about 70 by 990 m) was measured again after the repairs: 332 small places still have surfaces within a few millimetres of each other. About half have the same picture on both, the others are at most half a square metre each. The dunes of level 8 still have far-off surfaces that touch, both with the same picture.

Not tested: a real controller, a Steam Deck, a Windows PC, a real graphics card, two real computers, a game over the internet, any sound by ear.

## 26.2, 1 January 2027

### The realistic look for level 1, and everything Bread found while playing 26.0 and 26.1

| What | What was checked | Result |
|---|---|---|
| Realistic look, level 1 | Photographed surfaces, real light for each time of day, grass, sharper house fronts and trucks. CLASSIC is in DISPLAY OPTIONS. [Pictures](evidence/26.2-realistic.jpg) | PASS |
| Voices follow whoever is speaking | The sound is carried by the person, not by a spot on the ground | PASS |
| Dr. Pruitt at the seed plant no longer jumps | His place is measured through the whole scene | PASS |
| The two guards at the hay bales | They come out from behind the building and are still walking when the truck hits them. Nobody talks after being hit, and nobody cracks a joke into the scene. Alone and with two players | PASS |
| Flashlights | They drop, lie there and light the snow. [Pictures](evidence/26.2-flashlight.jpg) | PASS |
| Gunshots scare people | They duck or run, then calm down | PASS |
| Enemies vanishing for a moment | A crouching enemy was skipped while drawing. 1250 crouches, all drawn; the old version fails all 1250 | PASS |
| Bodies stretching | Skin and joints of 113 figures softened. 1344 moments of deaths measured: 13 cm at most, it was up to 80 cm. Asked of it was 11 cm, 41 moments are a little over | PASS with a remark |
| Flickering surfaces | Levels 2 to 18: from about 2500 square metres of surfaces lying in each other to about 150, half of that far off in the dunes of level 8. Levels 1 and 20 are too large for this measurement | PASS, levels 1, 19 and 20 not measured |
| A fence round Dr. Pruitt at the portals, levels 5 to 19 | Nobody gets to him from any side, a shot makes him run, then the gate opens. Its walls end at the ceiling, so nothing sticks up into the floor above. [Pictures 1](evidence/26.2-fences-1.jpg), [2](evidence/26.2-fences-2.jpg) | PASS |
| Objectives | All 133 are 50 characters or less. O, or holding VIEW, hides and shows them. The long text is on the map. [Picture](evidence/26.2-objectives.jpg) | PASS |
| The friends lobby | START FROM THE BEGINNING is there and chosen by itself, LOAD A SAVED GAME is called what it is, a new game no longer writes over a saved one, and the page fits the screen with five players. [Pictures](evidence/26.2-lobby.jpg) | PASS |
| Moving mouths | The people who talk move their lips while they do | PASS |
| Every level can be finished | A test player walks levels 3 to 19 from start to exit | PASS |
| Something happens every 20 seconds of walking | Longer in level 7 (20.7 s), level 11 (26.1 s) and level 17 (23.6 s), as before | FAIL in those three |

Not tested: a real controller, a Steam Deck, a Windows PC, a real graphics card, a game over the internet, any sound by ear.

## 26.1, 1 January 2027

### Elevators between levels 2 to 5, and a second puzzle in every level from 6 to 19

| What | What was checked | Result |
|---|---|---|
| Elevators | Levels 2, 3 and 4 start and end in an elevator you ride, level 5 starts in one. You can ride back up. The view stays yours. Alone in all four, two players riding together in levels 2 and 4. [Pictures](evidence/26.1-elevators.jpg) | PASS |
| Level 5 into 6 | Still the time portal, with the chase before it | PASS |
| A second puzzle, levels 6 to 19 | Footprints, the ice, four jars, the sundial, riddles, the lineage, the powder trail, the wanted poster, the paper round, the periscope, the set list, the numbers station, mall hits, the core samples. Each solved alone, and by two players with the same outcome for both. [Pictures](evidence/26.1-puzzles.jpg) | PASS |
| The first puzzles | All 14 solved again, alone | PASS |
| Every level can be finished | A test player walks levels 3 to 19 from start to exit | PASS |
| Something happens every 20 seconds of walking | Longer in level 7 (20.7 s), level 11 (26.1 s) and level 17 (23.5 s), as in 26.0 | FAIL in those three |

Six of the new puzzles take the place of an older task: the ice (floes, level 7), the sundial (four lamps, level 9), the powder trail (pushing the barrel, level 12), the periscope (church bells, level 15), the set list (piano keys, level 16), the numbers station (four radios, level 17).

Not tested: a real controller, a Steam Deck, a Windows PC, a game over the internet, any sound or tune by ear.

## 26.0, 31 December 2026

### Everything on the list in one update

| What | What was checked | Result |
|---|---|---|
| Friends are revived, nobody respawns | Ten seconds of holding use. Computer friends do it for you and each other. Everybody down: back to the last save. Alone, with computer friends, and two players. [Picture](evidence/26.0-revive.jpg) | PASS |
| Feature 1, scripted scenes | 38 scenes in levels 2 to 19. In every one the view stays yours, and what fell stays lying there. [Picture](evidence/26.0-scenes.jpg) | PASS |
| Feature 2, levels flow into each other | No LEVEL COMPLETE except after the last level. Go back through the gate and the dead still lie where they fell. Alone and two players | PASS |
| Features 5 and 13, smarter enemies | Cover, reloading out of sight, going round you, calling for help, one move for each kind. Every fight in levels 2 to 19 still ends | PASS |
| Feature 12, scrap, workbench, 36 kits | Every kit changes what its gun does, never more than two on a gun, never below nothing, kept through a level change and a save. [Pictures](evidence/26.0-workbench.jpg) | PASS |
| Feature 14, things that break and things to use | All 20 levels: windows, crates, lamps, pipes, drums, bells, pumps. [Pictures](evidence/26.0-things.jpg) | PASS |
| Feature 16, modifiers | Fast enemies, big heads, low gravity shells, each alone and together. The tank gets 1.4 times as fast, not twice. [Pictures](evidence/26.0-modifiers.jpg) | PASS, with that exception |
| 14 puzzles, levels 6 to 19 | Each one solved from start to finish, alone and with two players. Both machines agree at the end. [Pictures](evidence/26.0-puzzles.jpg) | PASS |
| The mayor and Dr. Pruitt | Spare him, shoot him or never meet him: each way changes level 20 and the ending. [Pictures](evidence/26.0-mayor.jpg) | PASS |
| Seen at the hay bales | The fight starts there, and the seed plant stands open. Not seen: as before | PASS |
| Kaeli, and Brett's new look | Playable, five in a co-op game, five in a vehicle, her own lines. [Picture](evidence/26.0-heroes.jpg) | PASS |
| One story, 20 levels | Notes on walls, the orange root that gets thicker, lines from everybody. [Picture](evidence/26.0-root.jpg) | PASS |
| The walk home and the last scene | From the valve to the last screen: alone, two players, and loaded again halfway from five places. [Pictures](evidence/26.0-ending.jpg) | PASS |
| Every level can be finished | A test player walks levels 3 to 19 from start to exit | PASS |
| Something happens every 20 seconds of walking | Longer in level 7 (20.7 s), level 11 (26 s) and level 17 (23.6 s), all three on the way to a lift or a ferry | FAIL in those three |

Also in it: new menus and sharp lettering, the glitches found in all levels, the marker only while Tab is held, new enemy gun sounds, weapons in 13 secret rooms, the elevator at the seed plant, no enemy gets into a safe room any more (some had no door), Danny outside the village office.

Not tested: a real controller, a Steam Deck, a Windows PC, a game over the internet, any sound by ear.

## 25.0, 31 December 2026

### Feature 11: a second fire on every weapon

Mouse wheel click, or Y on a controller. New: the burst of the Rotary Cannon and the flare of the long rifle. The other ten do what they did.

| Test from the plan | What was measured | Result |
|---|---|---|
| Every weapon has one | All twelve fired in a row. [Pictures](evidence/25.0-all-twelve.jpg) | PASS |
| Cost and wait are right | All twelve cost exactly what the plan says. Longest difference in the wait: 0.05 s | PASS |
| The screen tells the truth | Name and price, grey when you cannot pay, bar while it rests, for all twelve. [Pictures](evidence/25.0-line.jpg) | PASS |
| Never below zero | One round less than it costs: a click, nothing fired, nothing taken | PASS |
| A flare lights a dark room | It burns 20 s where it stuck, and 6 s on whoever it hits. [Before and after](evidence/25.0-flare.jpg) | PASS |
| The barrels have to cool | 40 bolts in 1.00 s, then no shot for 3.0 s with the trigger held | PASS |
| The reload rule holds | The second fire stops a reload at once and no round is lost. The freezer and the arc cannon need everything the gun holds, so there a reload runs on until it can be paid | PASS |
| Two players | Each sees and hears all twelve of the other's. [Pictures](evidence/25.0-two-players.jpg) | PASS |
| Controller | Y fires it, with simulated button presses | PASS |

Computer friends use it when three or more enemies stand close together, at your price, and never on one or two.
Changed besides: the needler, the shotgun and the railgun no longer fire a smaller second shot when the gun is nearly empty; they click. Long ammo numbers no longer run into each other.

Fixed on the way: a computer friend who went round a corner to reload could stay there for the rest of the fight. They step back out now.

Not tested: a real controller, a Steam Deck, a Windows PC, a game over the internet, the four new sounds by ear.

## 24.9, 31 December 2026

### Everything Bread asked for after playing 24.8, and a hunt for walls that are only pictures

| What was asked | What was checked | Result |
|---|---|---|
| The opening did not run smoothly | Longest pause in the whole opening: 317 ms before, 25 ms now (on a test machine without a graphics card) | PASS |
| More guidance, no waiting for Katlyn to start talking | Every scene has an objective and a marker; nothing waits for a friend. [Pictures](evidence/24.9-opening.jpg) | PASS |
| Friends walked through the pool table | They walk round tables | PASS |
| Trucks at the hay bales as if time is sped up | They drive at normal speed | PASS |
| A runaway truck hits the two guards, then you take the paper | Alone, two players, and with three computer friends | PASS |
| Seed plant: a reason you can't reach the doctor, no hostages | He is behind safety glass in bin 4's elevator, panics at the patient number and goes down. [Pictures](evidence/24.9-seed-plant.jpg) | PASS |
| Guards come in a truck | Three trucks, 12 guards, all step out of them; then bin 4 opens | PASS |
| Show where you are being shot from | Red marks in front, right, left and behind, gone after 1.5 s. [Pictures](evidence/24.9-damage-marks.jpg) | PASS |
| Dead enemies hanging in the air | Bodies fall to the floor. Left over: about 1 in 35 in level 2 and 1 in 70 in level 9 comes to rest slightly too high | PASS, with that rest |
| Blocks stop the puzzle | The block puzzles in all levels can be solved | PASS |
| Room signs through floors, spikes at the goo plant, the disc behind a console (levels 2 and 5) | Moved or cut to their own floor | PASS |
| Chicago: a wall that blocks a door and can be walked through | A distant tower stood in the soda fountain. It is gone | PASS |
| Chicago: double check the level | Every room looked at in 60 pictures. Also fixed: a black sheet across two stairs, two cellar doors and the kitchen stairs behind fake walls, the door to the roof bricked up, windows. [Pictures](evidence/24.9-chicago.jpg) | PASS |
| See through parts of bosses and enemies | All 103 characters checked from eight sides. Open or inside-out surfaces are now drawn solid. [Before and after](evidence/24.9-see-through.jpg) | PASS |

The same faults in other levels:

| What | Where | Result |
|---|---|---|
| Fake walls across stairs and shafts | 3, 4, 5, 11, 13, 16, 17, 18 | gone |
| Outside walls upstairs that you could walk through and fall from | 9, 11, 13, 14, 16, 17 | solid |
| Doors partly hidden by a drawn wall | boathouses (10), fort (12), theatre stage (14). [Pictures](evidence/24.9-doors.jpg) | clear |
| Posts, pillars, shelves, curtains and rocks you could walk through | over 300, levels 2 to 18 | solid, and enemies and friends walk round them |
| Posters and screens on upper floors that could not be used | 3 to 19 | work |

Checked again: levels 3 to 19 from start to exit with doors, lifts, chases, saving and bosses; two players in levels 3, 10, 14 and 16.

Known: enemies and bosses take about 12 percent longer to draw when 16 of them fill the screen (test machine). Level 14 has one walk of 21 seconds with nothing happening (the aim is 20), level 17 one of 20.1.

Not tested: a real controller, a real Steam Deck, a real Windows PC, playing over the internet, and the new sounds by ear.

## 24.8, 30 December 2026

### Level 1 begins in a new way: from the first second to the first fight

Everything happens around you while you walk and look for yourself. No scene takes the camera or your feet. Pictures: [kitchen to phone](evidence/24.8-opening-1.jpg), [stick to binoculars](evidence/24.8-opening-2.jpg), [first fight](evidence/24.8-first-fight.jpg).

| Scene | What was checked | Result |
|---|---|---|
| 1. Low | You start in your kitchen at 3.9 and falling. The juice in the fridge brings the number up and the room into focus. One juice is left for later | PASS |
| 1. Low | Stand there and do nothing: Katlyn comes up the stairs and puts a juice in front of you. Leave that too, and the day still goes on | PASS |
| 2. Your turn | You take the bong off the table yourself, and there is smoke to walk through. Nobody else holds it. If you stay away, Zak takes your turn | PASS |
| 3. Mister Henderson | Three trucks go by your window, then he stands in your yard in slippers. He speaks when you come close. You can look at his arm | PASS |
| 4. The phone | You pick it up and walk as far as the cord goes (3.5 m). Danny talks and hangs up. Outside: two slippers, nobody in them | PASS |
| 5. The drive | The hockey stick is by the door. Three friends walk out by themselves and sit in the truck. The radio plays, then holds one note near the plant. A truck comes at you in the middle of the road | PASS |
| 6. Hay bales | Binoculars go up and down when you like. All five things can be seen and each gets a line. Then it is evening | PASS, 5 of 5 |
| 7. Flashlight | Two guards and a dog come over the tracks. If you stay down they are beside you before they notice (29 s). Won with the hockey stick alone, 97 of 100 health left | PASS |
| 7. Flashlight | The paper can be read, your friends make a plan and go, the game saves, the village opens as before | PASS |
| All | You can walk and look during every scene | PASS |
| All | Walk straight out of the front door: your friends run after you and catch up | PASS |
| All | Start again after dying in the fight: you are back at the bales in the evening, not in the kitchen | PASS |
| All | Two players: as Brett and Justin, and as Katlyn and Zak with nobody playing Brett | PASS |
| All | Three computer friends: playing Brett, and playing Zak | PASS |

New: 22 spoken lines by the four (made with ElevenLabs), Mister Henderson and the guard (computer voices), a radio, a hum that gets a little stronger with every scene, a real window in the living room. There is no music before the first swing.

Checked again: levels 2 to 19 from start to exit, with their doors, lifts, bosses, saving and computer teammates, and the rest of level 1 with Danny, the police and the seed plant.

Not in this version: the rest of the new level 1. After the first fight it goes on as before.

Known: in a game with other players they do not see the hockey stick in your hands, only the swing. "I'm getting my coat" does not change what Katlyn wears.

Not tested: a real controller, a real Steam Deck, a real Windows PC, playing over the internet, and the new sounds by ear.

## 24.7, 30 December 2026

### Levels 16 to 19 rebuilt: a grand hotel, an embassy, a mall, a moon base

| Level | The place | What happened there | Pictures |
|---|---|---|---|
| 16 | State Street and the grand hotel: lobby, bedrooms, roof, and under them a still and a bar behind a wall of bottles | The bookkeeper hid the four ledgers and left a phone number. Everybody who drinks here now works here | [plan](evidence/24.7-level-16-floors.png), [pictures](evidence/24.7-level-16-rooms.jpg) |
| 17 | A parade square with an embassy, a tractor works and a wall. Under it a war room and a missile silo | Everybody has a button, and Pruitt sold them all the same one. One minute to midnight since Tuesday | [plan](evidence/24.7-level-17-floors.png), [pictures](evidence/24.7-level-17-rooms.jpg) |
| 18 | A dark shopping mall on two floors, with delivery tunnels below | Free cola on opening day. The customers never left. The night guard pulled the plug himself | [plan](evidence/24.7-level-18-floors.png), [pictures](evidence/24.7-level-18-rooms.jpg) |
| 19 | A base in the wall of a moon crater, with the time engine under it and a glass dome on top | A crew of six grew sugar until the sugar wanted more room | [plan](evidence/24.7-level-19-floors.png), [pictures](evidence/24.7-level-19-rooms.jpg) |

| Rule | Level 16 | Level 17 | Level 18 | Level 19 |
|---|---|---|---|---|
| 3. Everything new is met safely first. In brackets: health lost of 100 by standing still for four seconds | PASS. Gangsters: in the street (0) | PASS. Red guards: in the square (0) | PASS. Punks: in the hall (0) | PASS. Moon troops: in the crater (0) |
| Nobody attacks while you stand where you arrive | PASS, 48 s | PASS, 48 s | PASS, 50 s | PASS, 48 s |
| 4. Something every 20 seconds, walked from start to exit | PASS, longest gap 18.6 s | PASS, 18.6 s | PASS, 15.4 s | PASS, 8.2 s |
| 6. One working machine that changes the place | PASS. Four notes on the piano open the wall of bottles | PASS. Four radios in the right order open the bookcase | PASS. Three breakers switch the whole mall on over your head | PASS. A laser, turned with mirrors, opens the hatch to the engine |
| 7. Quiet stretches | PASS. Bedrooms, passage under the street, cloakroom | PASS. Side street, typists, last telephone | PASS. Delivery tunnel, cinema, lost and found | PASS. Crater, crew quarters, last airlock |
| 8. A ride | PASS. Liquor hoist, cellar to roof, 6.2 s | PASS. Lift past the missile, 3.6 s | PASS. Glass lift, 3.5 s | PASS. Gravity shaft, 4.9 s |
| 8. Changed when you come back | PASS. State Street, with the Bureau's cars | PASS. The square: tanks gone, sirens on | PASS. The hall, lit | PASS. The engine, stopped and floating |
| 15. Safe room and warning | PASS | PASS | PASS | PASS |
| Nobody gets stuck, every square tried | PASS, 1882 | PASS, 1554 | PASS, 2099 | PASS, 1652 |
| Doors, tried from both sides | PASS | PASS | PASS | PASS |
| Boss falls to his trick | PASS, 21 s | PASS, 34 s | PASS, 49 s | PASS, 13 s |
| Saving, loading, enemies finding you, a computer teammate, two players (machines and rides included) | PASS | PASS | PASS | PASS |

### New voices and sound effects

438 lines of Katlyn, Justin and Zak and 378 sound effects are new, made with ElevenLabs. Checked: every file is where the game looks for it, starts on time and is about as loud as the one it replaces. The old ones are kept, so any single one can come back.

Checked again: levels 2 to 15 from start to exit with their doors, bosses and teammates.

Known: the hardest meetings are the mirror lab in level 19 (27 to 63 health lost in four seconds of standing still) and the speakeasy in level 16 (62). In level 6 there is one open spot, down by the water, where an enemy that arrives can have nowhere to hide: 4 to 6 of 36 came into view there, all others in levels 2 to 19 came from out of sight.

Not tested: a real controller, a real Steam Deck, a real Windows PC, playing over the internet, and the sounds by ear.

## 24.6, 30 December 2026

### No more cutscenes

Every scene now happens around you. You keep your own eyes, your legs and your hands the whole time. Pictures: [living room, hay bales, seed plant, police, two time rings](evidence/24.6-live-scenes.jpg).

| Scene | You can walk and look, own eyes | It goes on |
|---|---|---|
| Living room | PASS | PASS, ends by itself after 23 s, then the phone rings |
| Hay bales | PASS | PASS, night comes after 74 s |
| Seed plant | PASS | PASS, a shot cuts Pruitt short and the fight starts |
| Police | PASS | PASS, they come at you right after |
| Pruitt at the time ring, levels 5 to 19 | PASS | PASS, you walk into the ring yourself |
| Three players in the living room and the seed plant | PASS | PASS, everybody sees the same line at the same time, nobody is moved or held |

### Found by playing

| What | Result |
|---|---|
| Level 7: the gun for the teleporter was missing | PASS. It lies in the middle in front of the gate, and if you walk into the ring without it, one is put in front of you |
| Level 8: the barge could not be walked and bullets hit nothing | PASS. The deck was walked in 16 directions. Both ends are closed with boards now. Bullets hit what you see, in all period levels |
| Seeing through buildings | PASS. 43 suspicious spots in levels 2 to 15 looked at in pictures |
| Writing across doorways | PASS. All writings and marks in levels 3 to 15 measured, 18 moved. One in level 6 lies 10 cm off a crooked rock wall |
| Muzzle flash out of nowhere | PASS. It was your own reflection's. Only the mirror sees it now |
| Boss bar and weak spot hint too early | PASS. Not shown in any of the other rooms, there as soon as you meet him |
| Lifts crush what is under them | PASS. Enemy dies, you die, riding it or standing beside it is safe |
| A wall in front of the portal in level 8 | PASS. The way to every portal is walked in the test of every level |
| Industrial stairs in Rome | PASS. They were the lab's. Levels 9 to 15 have stairs of their own time. Card readers beside locked doors became iron locks with a keyhole, painted warning stripes are gone |

### Levels 13 to 15 rebuilt: a mining town, a factory district, a hill at war

| Level | The place | What happened there | Pictures |
|---|---|---|---|
| 13 | One bent street, rooms and a footbridge above it, a silver mine and a big hole below | The mine ran out. The company paid in cans, and hired the gang as its bank | [plan](evidence/24.6-level-13-floors.png), [pictures](evidence/24.6-level-13-rooms.jpg) |
| 14 | A market square with sewers under it, workshops over it and roofs on top | Pruitt sold the works a tonic. They stopped sleeping, then they were replaced with springs | [plan](evidence/24.6-level-14-floors.png), [pictures](evidence/24.6-level-14-rooms.jpg) |
| 15 | A hill dug full of holes by both sides, and what is left of the village | Both sides eat Pruitt's ration. Nobody remembers which side they are on | [plan](evidence/24.6-level-15-floors.png), [pictures](evidence/24.6-level-15-rooms.jpg) |

| Rule | Level 13 | Level 14 | Level 15 |
|---|---|---|---|
| 3. Everything new is met safely first. In brackets: health lost of 100 by standing still for four seconds | PASS. Outlaw: asleep at the siding (0). Vultures: on a dead horse. Dynamiter: far off on the footbridge | PASS. Constable: under a lamp, his back to you (0). Stalker: along the roofs, long before you get there. Clockwork: unfinished on a bench | PASS. Infantryman: writing a letter (0). Flamer: across the wire. Patient: asleep in the first bed |
| Nobody attacks while you stand where you arrive | PASS, 48 s | PASS, 50 s | PASS, 48 s |
| 4. Something every 20 seconds, walked from start to exit | PASS, longest gap 17.5 s | PASS, 17.4 s | PASS, 7.9 s |
| 6. One working machine that changes the place | PASS. The mine hoist: the wheels on the tower turn, and it takes you down | PASS. The great steam engine: three valves, then its hoist lifts you to the roofs | PASS. The field gun: two wheels lay it, one cord fires it, and the front of the bunker is gone |
| 7. Quiet stretches | PASS. Siding, rooms over the hotel, vestry | PASS. Flusher's lodge, clock, keeper's room | PASS. Dugout, tunnel, last dry room |
| 8. A ride | PASS. Cage 3.6 s, ore cart 16.5 s | PASS. Hoist, 9 m up, 4.9 s | None in this one |
| 8. Changed when you come back | PASS. The street after the mine opens | PASS. The engine house, running | PASS. No man's land, with the hill open and shells falling |
| 15. Safe room and warning | PASS | PASS | PASS |
| Nobody gets stuck, every square tried | PASS, 1569 | PASS, 1532 | PASS, 1365 |
| Doors, tried from both sides | PASS | PASS | PASS |
| Boss falls to his trick | PASS | PASS | PASS |
| Saving, loading, enemies finding you, a computer teammate, two players (machines and rides included) | PASS | PASS | PASS |

Also changed: outlaws fire four shots instead of six, each a little weaker. Enemies no longer walk against a wall when you stand among furniture.

Checked again: levels 2 to 12 from start to exit with their doors, bosses and teammates, the police with three players, and level 20.

Known: the hardest meetings are the old workings in level 13 (19 to 66 health lost in four seconds of standing still between two outlaws) and the workshop in level 14 (52).

Not tested: a real controller, a real Steam Deck, a real Windows PC, playing over the internet, and the sounds by ear.

## 24.5, 30 December 2026

### Levels 10 to 12 rebuilt: a fjord, a castle, a pirate harbour

| Level | The place | What happened there | Pictures |
|---|---|---|---|
| 10 | A village on a fjord: beach, boathouses, street, watch hill, mead hall over it all | A merchant gave every ship one free crate. Nobody has slept in 31 days | [plan](evidence/24.5-level-10-floors.png), [pictures](evidence/24.5-level-10-rooms.jpg) |
| 11 | A castle under siege: camp, tunnel, cellar, town, walls, keep, chapel, dungeon | The army went home, supper still on the fire, because they saw something fly | [plan](evidence/24.5-level-11-floors.png), [pictures](evidence/24.5-level-11-rooms.jpg) |
| 12 | A harbour with a tide: quay, tavern, town, fort, smugglers' caves, the reef outside | They buy teeth. The captain is dead and still gives orders | [plan](evidence/24.5-level-12-floors.png), [pictures](evidence/24.5-level-12-rooms.jpg) |

| Rule | Level 10 | Level 11 | Level 12 |
|---|---|---|---|
| 3. Everything new is met safely first. In brackets: health lost of 100 by standing still for four seconds | PASS. Viking: in the street (0). Archers: up on the watch hill (13). Skeletons: in the barrow (36) | PASS. Knights: across the yard (0). Crossbows: on the wall walk (19). Skeletons: in the dungeon (19) | PASS. Pirates: along the quay (0). Skeletons: in the caves (0). Bombardiers: in the fort (23) |
| Nobody attacks while you stand where you arrive | PASS, 70 s | PASS, 70 s | PASS, 48 s |
| 4. Something every 20 seconds, walked from start to exit | PASS, longest gap 12.8 s | PASS, 18.3 s | PASS, 14.3 s |
| 6. One working machine that changes the place | PASS. A crane lifts a longship into the water | PASS. Two chains drop the drawbridge, then the trebuchet knocks a hole in the inner wall | PASS. A gate lets the tide out, so you can walk the harbour floor. A second one lets it back in |
| 7. Quiet stretches | PASS. Beach, loft, last boathouse | PASS. Tunnel, bedrooms, last room | PASS. Cove, rooms over the tavern, last room |
| 8. A ride | PASS. Longship across the fjord, 9.7 s | None in this one | PASS. The galleon comes up 4.5 m with the water, you on deck, 10.1 s |
| 8. A disaster, changed when you come back | PASS. The harbour without its ship | PASS. The wall that is not there any more | PASS. The fort's own guns sink the galleon, and she stays down |
| 15. Safe room and warning | PASS | PASS | PASS |
| Nobody gets stuck, every square tried | PASS, 1315 | PASS, 1028 | PASS, 1451 |
| Doors, tried from both sides | PASS | PASS | PASS |
| Boss falls to his trick | PASS | PASS | PASS |
| Saving, loading, enemies finding you, a computer teammate, two players (machines and rides included) | PASS | PASS | PASS |

The first view on arriving: [levels 10, 11 and 12](evidence/24.5-first-views.jpg).

### Fixed

The stone lift in level 8 and the lion's cage in level 9 slid 1.5 m sideways when they were let go. In level 8 that left a gap you could fall through. PASS: walked and ridden again alone, with a computer teammate and with two players.

Checked again: levels 2 to 9 from start to exit, and all their doors. All pass.

Known: the hardest first meetings are the mead hall (51), the great hall (57) and the tavern (58). They come after easier ones.

Not tested: a real controller, a real Steam Deck, a real Windows PC, playing over the internet, and the sounds by ear.

## 24.4, 30 December 2026

### Levels 6 to 9 rebuilt as places somebody built, or that grew that way

| Level | The place | What happened there | Pictures |
|---|---|---|---|
| 6 | A river valley, a dam of logs, caves where the river used to run | They dammed the river to get at the nests and took the eggs | [plan](evidence/24.4-level-6-floors.png), [pictures](evidence/24.4-level-6-rooms.jpg) |
| 7 | A hunters' camp in a mountain pass, with a frozen lake and a hollow under it | Pruitt sold them a heater. They let their fires go out. The heater ran four days | [plan](evidence/24.4-level-7-floors.png), [pictures](evidence/24.4-level-7-rooms.jpg) |
| 8 | A pyramid still being built: quay, yard, ramp, one shaft down the middle | The men were paid in bread, then in sweets. Now they don't stop | [plan](evidence/24.4-level-8-floors.png), [pictures](evidence/24.4-level-8-rooms.jpg) |
| 9 | One arena: street, arcade with a wine bar and a shrine, seats above, cages below | Free samples at the gate. The crowd has not gone home since | [plan](evidence/24.4-level-9-floors.png), [pictures](evidence/24.4-level-9-rooms.jpg) |

| Rule | Level 6 | Level 7 | Level 8 | Level 9 |
|---|---|---|---|---|
| 3. Everything new is met safely first. In brackets: health lost of 100 by standing still for four seconds | PASS. Raptor: runs along the far bank first (24). Spitters: on a shelf above the water (0) | PASS. Caveman: one alone, far out on the snow (39). Sabre tooth: walks the ledges first (0) | PASS. Mummies: up on the ledge, dragging a stone (30). Jackal: alone on the quay wall (45). Bull: behind his fence | PASS. Legionary: back turned (0). Lion: behind bars (0). Minotaur: asleep, seen from the seats |
| Nobody attacks while you stand where you arrive (40 seconds), nor in the first steps out of it. First hit after walking out | PASS, 8.8 s | PASS, 10.6 s | PASS, 10.1 s | PASS, 13.4 s |
| 4. Something every 20 seconds, walked from start to exit | PASS, longest gap 11.0 s | PASS, 15.7 s | PASS, 12.3 s | PASS, 15.1 s |
| 6. One working machine that changes the place | PASS. A winch opens the dam, the river comes back and lifts the raft | PASS. A hoist with a net of stones pulls a sledge up the cliff | PASS. Mirrors bring the sun in, the stone in front of the last stair sinks | PASS. Your three neighbours push the big winch round, and the cages come down |
| 7. Quiet stretches | PASS. Gully, burrow, last cave | PASS. Edge of the snowfield, hot spring, last cave | PASS. Boat, foreman's ledge, last room | PASS. First court, shrine, last cage |
| 8. A ride | PASS. Raft | PASS. Sledge | PASS. Stone lift, from the open top to the bottom | PASS. Lion's cage, up into the middle of the show |
| 8. Changed when you come back | PASS. The river bed | PASS. The ice cave | PASS. The hall of Ra | PASS. The sand, from outside, above and inside |
| 15. Safe room and warning | PASS | PASS | PASS | PASS |
| Nobody gets stuck, every square tried | PASS, 988 | PASS, 1142 | PASS, 1477 | PASS, 1161 |
| Doors, tried from both sides | PASS | PASS | PASS | PASS |
| Boss falls to his trick | PASS | PASS | PASS | PASS |
| Saving, loading, enemies finding you, a computer teammate, two players (ride and machine included) | PASS | PASS | PASS | PASS |

The first view on arriving now looks into the place, with the time ring behind you: [levels 6, 7 and 8](evidence/24.4-first-views.jpg).

### Brett in Bread's own voice

PASS: all 152 lines load the new recordings, first takes as they are. Three were followed through to playing inside level 9.

Checked again: levels 2 to 5 from start to exit, and all their doors. All pass.

Known: in level 10, still the old layout, archers find you after about 16 seconds of standing still. It gets rebuilt next. A few test splashes of blood hang slightly over an edge in level 9 (3 of 547), as in level 2.

Not tested: a real controller, a real Steam Deck, a real Windows PC, playing over the internet, and the sounds by ear.

## 24.3, 30 December 2026

### Doors that fit, a valve that turns, places that tell what happened

Three wishes after playing 24.2. They are now rules for every later level too.

| Wish | Result | Evidence |
|---|---|---|
| Entrances and exits make sense visually | PASS | 14 kinds of door, chosen by what the room is for: barred gates (kennels, cells), a chain link gate (Dispatch), roller doors (stores, workshop, road tunnel), fire doors (corridors, stairs), doors with portholes and no handles (canteen, kitchen, laundry, operating room), thick doors with a long handle (cold store), hatches with a wheel (drain, goo, silo), louvred doors (plant room, generators), guards' doors with a slot, glass doors (lobbies), wood and frosted glass (offices), lift doors. Only lifts, test chambers and her own room still slide. All 75 doors tried from both sides: open, swing away from you, shut again. [Kennels, stores, kitchen](evidence/24.3-doors.jpg) |
| The valve is round and turns | PASS | A cast wheel with five spokes. It makes two and a quarter turns in five pulls, on both machines in a two-player game, and stays turned after loading. Also: breaker levers swing down, control rods slide out, the windlass (level 11) and the steam valves (level 14) turn. [Valve](evidence/24.3-valve.jpg) |
| Each map tells a story | Built, your eyes decide | 2: something came in a crate marked KEEP COLD and went to the canteen the way the food goes. 3: Walt switched the power off himself, and says why on every breaker. 4: number seventeen got out on a rope of sheets and lives in Storage. 5: she took over desk by desk, and one technician nearly stopped her. [Pictures](evidence/24.3-stories.jpg) |

Checked again: walking levels 2 to 5 from start to exit (longest quiet gap 18.3 s), all 21 parts of the getting-stuck test, saving and loading, enemies finding you through doors, a computer teammate, and two players on levels 3 to 5. All pass.

Known: in level 2, 6 of 585 test splashes of blood hang partly over an edge. That was so in 24.2 as well.

Not tested: a real controller, a real Steam Deck, a real Windows PC, playing over the internet, and the new door sounds by ear.

## 24.2, 30 December 2026

### Levels 3, 4 and 5 rebuilt as buildings with stacked floors

The verdict on level 2 was good, and the wish was for several floors. These three levels are real buildings now: whole floors on top of each other, joined by stairwells, with halls that go through all of them.

| Level | The place | Floors | Pictures |
|---|---|---|---|
| 3 | The utilities block: water, power, clean sheets and guard dogs for the lab | 3 | [floor plans](evidence/24.2-level-3-floors.png), [rooms](evidence/24.2-level-3-rooms.jpg) |
| 4 | The test wing: chambers round a hall with the Cube, watchers above, waste and storage below | 3 | [floor plans](evidence/24.2-level-4-floors.png), [rooms](evidence/24.2-level-4-rooms.jpg) |
| 5 | A missile silo with a computer in it. Her eye hangs in the shaft | 4 | [floor plans](evidence/24.2-level-5-floors.png), [rooms](evidence/24.2-level-5-rooms.jpg) |

The map in the game shows one floor at a time and says when the goal is upstairs or downstairs: [picture](evidence/24.2-map-by-floor.jpg).

| Rule | Level 3 | Level 4 | Level 5 |
|---|---|---|---|
| 3. Everything new is met safely first. In brackets: health lost of 100 by standing still for four seconds | PASS. Hazmat: seen from the corridor window (52). Hound: behind mesh (0). Volunteer: asleep in the stores (0) | PASS. Drone and android: behind the glass of chamber 2 (25, 37). Turret: one, facing away (0). Trooper: seen from the walkway above (34) | PASS. The eye: from the lobby window. Androids: at desks, backs turned (8). Jumper: behind the shelves (8). The Warden: from the gallery above |
| 4. Something every 20 seconds, walked from start to exit | PASS, longest gap 17.4 s | PASS, 11.7 s | PASS, 18.3 s |
| 6. One working machine that changes the place | PASS. Three breakers bring back the light, then a valve drains the basin and frees the door in its wall | PASS. Mirrors carry a beam across chamber 4, square by square, and open the way to Recovery | PASS. Each power cell puts out a third of her light. After the last one the eye falls down the shaft and lies there |
| 7. Quiet stretches | PASS. Laundry, drain, crew room | PASS. Changing room, observation, scrub room | PASS. Lobby, typing room, waiting room |
| 8. Changed when you come back | PASS. Lit, and the hall is dry | PASS. The hall goes dark once the machines are smashed | PASS. The shaft after the fall |
| 15. Safe room and warning | PASS | PASS | PASS |
| Nobody gets stuck, every square tried | PASS, 746 | PASS, 1180 | PASS, 1334 |
| Enemies find you over the stairs | PASS, 11 to 19 s | PASS, 16 to 23 s | PASS, 19 to 32 s |
| Enemies arrive out of sight | PASS | PASS | PASS |
| The boss can be beaten by someone who knows the trick | No boss in this level | PASS, the Surgeon in 28 s | PASS, the Overseer in 24 s |
| Two players agree on doors, machine, boss and exit | PASS | PASS | PASS |
| A computer teammate follows over all floors | PASS | PASS | PASS |

Three players were tried in level 3 only. The eye: found a player standing in the open once in 45 seconds and cost 5 health, never saw one behind a wall.

Not tested: a real Windows PC, a real controller, a real Steam Deck, playing over the internet, and how it sounds. Levels 6 to 19 are still the old ones.

## 24.1, 30 December 2026

### Level 2 rebuilt as one building

The verdict on 24.0 was: too angular, high areas that made no sense, not an actual place. The level is now built from a [floor plan](evidence/24.1-level-2-floor-plan.png): rooms share thin walls, corners are square, ceilings are as high as the work in the room needs. The only thing upstairs is the dispatch office, which has to see the lift, the racks and the lorries. Pictures: [the rooms](evidence/24.1-level-2-rooms.jpg), [the map in the game](evidence/24.1-level-2-map.png).

| Rule | Result | Measured |
|---|---|---|
| 3. Everything new is met safely first | PASS | Guard: one alone in reception, back turned. Patient: asleep in the cold store. Riot guard: one alone in Security, then three after the alarm. Drone: seen killing somebody down the racks. Four seconds of standing still costs 18, 0, 33 and 39 of 100 health |
| 4. Something every 20 seconds | PASS | Walked from start to exit at walking speed: longest gap 11.3 s, with the offices and lockers 11.8 s |
| 6. One working machine | PASS | The switchboard feeds the goods lift. What you switch off changes the building: reception goes dark, the cold store opens a second way into Receiving, or the fan in the air duct stops |
| 7. Quiet stretches | PASS | The music steps back in the plant room, the break room and the kitchen |
| 8. Changed when you come back | PASS | Reception is red, with five more guards, once you have the yellow card |
| 15. Safe room and warning | PASS | Break room: 12 of 12 checks (saves, you get up there, the dead stay dead, no enemy gets in) |
| A gap only a slide fits | PASS | The shutter of the tool crib. Inside is a switch that lifts it, so nobody is shut in |
| Nobody gets stuck | PASS | Tried on all 776 squares |
| Enemies find the doors | PASS | Six chases from room to room, 5 to 15 s each |
| The boss can be beaten | PASS | The Chief in 25 s by a player who knows his trick |
| Two and three players, and a computer teammate | PASS | Switchboard, lift, events, boss and exit agree on both machines, 20 of 20. The teammate rides the lift and takes the stairs |

Taken out: the ledge that only a dash reached. It was one of the high places without a reason.

### Boss weak spots

After 45 seconds of fighting a boss without finding the trick, a box says what his weak spot is. [Picture](evidence/24.1-weak-spot-popup.jpg).

| Test | Result | Measured |
|---|---|---|
| Every boss has one | PASS | 21 of 21, at 45.0 s, on screen for 9 s |
| The fight goes on | PASS | The game does not pause and the camera is not touched |
| It stays away if you found the trick yourself | PASS | |
| Two players | PASS | Both see it |

Not tested: a real Windows PC, a real controller, a real Steam Deck, playing over the internet, and how it sounds.

## 24.0, 30 December 2026

### New level 2: Receiving

One tall hall with every department round it. Map: [level 2](evidence/24.0-level-2-map.png). Pictures: [the rooms](evidence/24.0-level-2-rooms.jpg), [the hall lit, dark, through the glass, and after the alarm](evidence/24.0-hall-light-dark-alarm.jpg).

| Rule | Result | Measured |
|---|---|---|
| 3. Everything new is met safely first | PASS | Guard: one alone at the front door. Patient: asleep in the cold store. Riot guard: one alone in Security, then three after the alarm. Drone: seen killing somebody across the room, wakes four seconds later. Standing still in front of each for four seconds costs 22, 24, 0 and 15 of 100 health |
| 4. Something every 20 seconds | PASS | Walked from start to exit at walking speed: longest gap 12.1 s. By the back corridor 19.8 s |
| 6. One working machine | PASS | The switchboard: mains 100, the lift wants 60. Everything you need is written on it. Too much and it trips. It feeds the lift that takes you to the gallery, and what you switch off changes the rooms: the hall goes dark, the cold store opens, the fan in the duct stops |
| 7. Two quiet stretches | PASS | Plant room and break room, and the service corridor if you go that way: the music drops to 12 % |
| 8. A place that has changed when you come back | PASS | The hall is red, with an alarm and five more guards, once you have the yellow card. The ride and the disaster of this chapter come in levels 3 and 5, as planned |
| 15. Safe room and warning | PASS | Break room: saves by itself and at the machine. After dying you get up there with your cards, guns and ammunition, the dead stay dead, what you took stays taken. No enemy gets in. A board over the next door says there is no way back. Upgrades and fast travel come with features 12 and 2 |
| Locked door seen before its key | PASS | Security (blue), Receiving (yellow) and the break room (red) all open off the hall |
| A gap only a slide fits | PASS | Shutter 0.92 m up in Receiving: walking and crouching are stopped, a slide goes in and out again |
| A gap only a dash crosses | PASS | Ledge to ledge in Receiving: a running jump falls short, with a dash you are across |
| Nobody gets stuck | PASS | Tried on all 1057 squares |
| Enemies arrive out of sight | PASS | 36 of 36 arrive, none in view |
| The boss can be beaten | PASS | The Chief in 32 s by a player who knows his trick |
| Two players, and a computer teammate | PASS | Switchboard, lift, events, boss and exit agree on both machines, 20 of 20. The computer teammate rides the lift with you |

Not tested: a real Windows PC, a real controller, a real Steam Deck, playing over the internet, and how it sounds.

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
