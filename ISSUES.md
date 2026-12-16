# REMASTER: everything to fix before we publish

Written 16 December 2026, from the code on `main` at commit `4b02b66`.

REMASTER was made in a weekend for the SHIFT Game Jam. This is the full list of what stands between that version and a public release on PC, from things that could stop the release down to small polish.

## How to read this

**Priority**

| Mark | Meaning |
|---|---|
| **P1** | Fix or settle before anyone outside the team gets the game |
| **P2** | Players will notice. Fix before a paid or wide release |
| **P3** | Polish and clean-up |

**Evidence**

| Mark | Meaning |
|---|---|
| Measured | We ran the game and measured it |
| Code | The code or settings prove it |
| Test | Likely, but somebody has to play, measure or look it up to be sure |
| Rules | Comes from the linked official page |

File names are in `Assets/Scripts` unless a path is given. Line numbers are for commit `4b02b66`.

## Start here

1. **Voice licence (REL-1).** If the voice lines were made on a free ElevenLabs plan, we can't sell the game with them, and upgrading later doesn't fix it.
2. **The name "TINY KEEP" (REL-2).** A commercial game called TinyKeep is already on Steam.
3. **The boss fight can lock your mouse (BUG-1).** Walk backwards out of the fight and you can't look around any more.
4. **No settings menu and no saving (UI-1, GAME-1).** Players can't change volume, mouse speed or graphics, and quitting loses everything.
5. **N, P and B skip rooms with one key press (BUG-2).** They were added for jam judges.
6. **The game keeps running when you Alt-Tab (BUG-3).**
7. **Flashing and constant screen movement have no warning and no off switch (ACC-1, ACC-2).**
8. **Controller players can't see their buttons or quit (INP-1, INP-2).**
9. **No tested release build.** Every performance number we have comes from the Unity Editor (PERF-1).

## What we want help with

These need an experienced Unity engineer more than they need our time.

| Question | Issues |
|---|---|
| How should we draw a world that is built in code at runtime: combine meshes, GPU instancing, or bake it into a scene? | PERF-3, PERF-4 |
| What is the best way to make the full-screen sketch effect cheaper on weak GPUs and at 4K? | PERF-5 |
| Should we leave the Built-in Render Pipeline for URP, when, and how do we carry our two custom shaders over? | URP-1 to URP-10 |
| Bake the generated textures into files, or generate them faster? | PERF-2 |
| What is the right way to start eight music layers in sync? | AUD-1 |
| How do we build a repeatable performance test? The game can already play itself with `-autopilot`. | PERF-1, TEST-2 |

## 1. What we measured

First pass on 16 December 2026, **in the Unity Editor**, on Unity 6000.6.6f1 (the team uses 6000.3.26f1), with an RTX 3050 laptop and a 2560x1440 game view. These are short runs on one PC. A real build will give different numbers.

| What | Result |
|---|---|
| Room 1, whole frame | 9.2 ms typical (about 109 fps), 12.0 ms at the 95th percentile |
| GPU time per frame | about 3.9 ms, of which the sketch effect is about 1.3 ms |
| CPU time to submit the cameras' rendering | about 3.1 ms |
| Draw calls | about 460 in one sampled frame, with about 2,100 renderers in the scene |
| All of `GameManager.LateUpdate` (handheld, world and boss animation) | about 0.6 ms and 1.4 KB of garbage per frame |
| Boss fight, one run | 8.1 ms typical, 20.6 ms at the 99th percentile, one 44 ms frame when the Captain breaks apart |
| Building the game with its textures, as at launch | one frozen frame of about 1.6 s, of which about 1.2 s is drawing textures |
| Returning to the title (textures are kept) | one frozen frame of about 0.5 s |

The handheld screen was our first suspect. At 0.6 ms or less, it is not the main cost on this PC.

## 2. Legal and release

| ID | Priority | Issue | Evidence |
|---|---|---|---|
| REL-1 | **P1** | **Check which ElevenLabs plan made our 11 voice lines.** [ElevenLabs says](https://elevenlabs.io/docs/help-center/legal/can-i-publish-the-content-i-generate-on-the-platform) free-plan audio can't be used commercially, even after upgrading, and needs credit when published. If it was the free plan, record the lines again on a paid plan or with a person. | Test: check the account |
| REL-2 | **P1** | **"TINY KEEP" is almost the name of an existing game.** [TinyKeep](https://store.steampowered.com/app/278620) (2014, Phigames) is still on sale on Steam. Our name is on the old game's logo, the title screen, the handheld and the wall poster. Rename it or get proper advice. | Code |
| REL-3 | **P1** | **AI content must be declared.** [Steam](https://partner.steamgames.com/doc/gettingstarted/contentsurvey) asks about AI-made content that players see or hear, and [itch.io](https://itch.io/docs/creators/quality-guidelines) asks creators to tag it. `CREDITS.md` lists AI help with voices, pixel art, the sound script and the model script. | Rules |
| REL-4 | **P1** | **No credits in the game.** The results screen says "see CREDITS", but there is no credits screen (`Hud.cs:779`). | Code |
| REL-5 | **P1** | **Credits are unfinished.** Team name and members still say "fill in" in `CREDITS.md` and `docs/SUBMISSION.md`. | Code |
| REL-6 | P2 | **Font licences don't reach players.** The OFL texts are packed inside the build where nobody can read them. Put them next to the game or in the credits. | Code |
| REL-7 | P2 | **"REMASTER" is hard to search for.** Many games have "Remastered" in the title. Consider a subtitle or a more distinctive name. | Test |
| REL-8 | P2 | **Steam has waiting times.** [Steam Direct](https://partner.steamgames.com/steamdirect) costs $100 per game. First releases need 21 days after paying, and a public "coming soon" page for at least two weeks. Review takes 1 to 5 days. | Rules |
| REL-9 | P2 | **No store material.** We have no trailer, capsule art, store description, age-rating answers or support contact. The text in `docs/SUBMISSION.md` is written for jam judges. | Code |
| REL-10 | P2 | **The screenshots in `docs/screens` are out of date.** They show 8 rooms and the old floating window instead of the handheld. | Code |
| REL-11 | P2 | **Jam text is still in the game:** "SHIFT Game Jam 2026" and "theme: Between Two Worlds" on the title, and "everything made during the jam" on the results (`Hud.cs:370`, `779`). | Code |
| REL-12 | P2 | **No licence file in a public repository.** By default nobody else may reuse the code. Decide if that is what we want, and whether the repository should stay public. | Code |
| REL-13 | P2 | **No privacy note.** The "send hardware statistics" setting is on (`submitAnalytics: 1`). Find out what is sent, then turn it off or tell players. | Test |
| REL-14 | P2 | **The .exe isn't signed.** Windows may warn players when they download it outside a store. | Test |
| REL-15 | P2 | **Nobody outside the team has tested a release.** Plan a playtest with people who have never seen the game. | Test |
| REL-16 | P3 | **Windows only.** There are no Mac or Linux builds, and Steam Deck is untested. | Code |

## 3. Bugs

| ID | Priority | Issue | Where | Evidence |
|---|---|---|---|---|
| BUG-1 | **P1** | **Backing out of the boss fight locks the mouse.** Start the fight, hold S, go down the corridor into room 5. You can't look around, the handheld is gone, and the fight bars and fast music stay on. Dying or restarting room 5 doesn't fix it. Walking back in, skipping or quitting does. Only the boss room's code releases the mouse, and it stops running once you leave. | `BossFight.cs:265`, `GameManager.cs:458-471`, `PlayerController.cs:104` | Code |
| BUG-2 | **P1** | **One press of N, P or B moves you to another room, with no confirmation.** Many players expect P to mean pause. P also marks that room and every later one as not cleared, and after the Captain is beaten it brings him back. The number keys do the same from the pause menu. | `GameManager.cs:392-398`, `351-366` | Code |
| BUG-3 | **P1** | **The game doesn't pause when you Alt-Tab.** Guards, the Captain and the timer carry on, so you can lose hearts while away. | `GameManager.cs:162` | Code |
| BUG-4 | P2 | **The boss room's doorway is a safe spot.** The Captain can't come close to the wall, so his charge can't reach you there, but your sword can reach him. The camera also ends up in front of you. | `BossFight.cs:231-239`, `1123-1125` | Code, try it |
| BUG-5 | P2 | **A blinking plank can look solid when it isn't (room 5).** If you step on one for the first time just before it disappears, the "sketch in" effect makes it visible again while it is gone. | `Fx.cs:141-148`, `GameManager.cs:917-928` | Code |
| BUG-6 | P2 | **The Captain's voice ignores pause.** The line plays to the end behind the pause menu. Then the scene waits in silence after you resume. | `GameManager.cs:432-439` | Code |
| BUG-7 | P2 | **On-screen messages run out while paused,** including the only explanation of the fight controls. | `Hud.cs:792` | Code |
| BUG-8 | P2 | **It is easy to skip the results by accident.** Any key skips the ending, and the next Enter or Space closes the score card at once. It says "play again" but goes to the title. | `GameManager.cs:415-417` | Code |
| BUG-9 | P3 | **The key that skips the Captain's last line also acts in the fight,** so you swing or roll straight away. | `BossFight.cs:306`, `463`, `620`, `634` | Code |
| BUG-10 | P3 | **Restarting during the boss scene breaks the story.** After the sword is drawn, Esc then R replays the scene with the sword already in hand. | `BossFight.cs:193-208`, `309` | Code |
| BUG-11 | P3 | **Restarting during the Captain's last words brings him back** with a third of his health. | `BossFight.cs:197-203`, `428-430` | Code |
| BUG-12 | P3 | **The camera flies across the level** if you press P within about 0.75 s of getting control back after the win. | `BossFight.cs:213`, `1061-1066` | Code |
| BUG-13 | P3 | **Guards and slimes freeze while you are in a corridor,** including a guard that is chasing you. | `GameManager.cs:474-482` | Code |
| BUG-14 | P3 | **A guard can notice you through a wall (room 4).** The check uses distance only. | `GameManager.cs:713` | Code |
| BUG-15 | P3 | **Walking back one room and returning heals you fully,** for free. | `GameManager.cs:540` | Code |
| BUG-16 | P3 | **Pause then 1 isn't a fresh run.** It keeps the time, coins, falls and hits. | `GameManager.cs:317`, `351-366` | Code |
| BUG-17 | P3 | **The old game's screen shake depends on frame rate.** It lasts 0.17 s at 60 fps but 0.07 s at 144 fps. | `PixelGame.cs:50` | Code |
| BUG-18 | P3 | **The timer can show "0:60.0",** and shows a comma instead of a dot on some Windows languages. | `Hud.cs:783-788` | Code |
| BUG-19 | P3 | **The Captain may push you into a wall,** making you jitter. | `BossFight.cs:272-273`, `PlayerController.cs:70-75` | Test |
| BUG-20 | P3 | **Typing sounds play behind the results card.** | `IntroDirector.cs:208-219`, `395` | Code |
| BUG-21 | P3 | **Skipping the intro leaves its caption over room 1** for about 0.75 s. | `IntroDirector.cs:308-309` | Code |
| BUG-22 | P3 | **The pop animation on notes and popups gets cut short,** because the wobble effect overwrites their size 7 times a second. | `Boil.cs:27-28` | Code |
| BUG-23 | P3 | **Tab during the boss fight makes a sound but shows nothing,** and changes how the handheld is held later. | `GameManager.cs:383` | Code |
| BUG-24 | P3 | **A missing 3D model becomes a white box with no error,** so a broken build could ship unnoticed. | `Props.cs:21`, `49-59` | Code |

## 4. Game design

| ID | Priority | Issue | Where | Evidence |
|---|---|---|---|---|
| GAME-1 | **P1** | **Nothing is saved.** "checkpoint!" only lasts until you quit. There is no Continue, and no best time or rank. | whole project | Code |
| GAME-2 | **P1** | **The game is very short.** Our own notes say about six minutes. Decide: free game, longer game, or demo. | `docs/SUBMISSION.md` | Code |
| GAME-3 | **P1** | **Rooms 1 to 5 never explain failure.** Help messages were turned off there on purpose. Now, when no route is left in room 1, you are moved to the start with no reason given. Losing your last heart and being bitten by an invisible slime aren't explained in words either. | `Hud.cs:719-722`, `GameManager.cs:984-1007`, `1075` | Code |
| GAME-4 | P2 | **"stuck? N next room, B boss fight" is on screen all the time outside the fight,** inviting players to skip a six-minute game. | `Hud.cs:235-238`, `489-495` | Code |
| GAME-5 | P2 | **The rank is easy to cheat.** Press B on the title and beat the Captain with no coins, and you still get a B. Falls, hits and skipped rooms don't count. | `Hud.cs:761-768` | Code |
| GAME-6 | P2 | **The timer runs during the boss scene,** so skipping the story improves your rank. Nothing explains what each rank needs. | `GameManager.cs:450` | Code |
| GAME-7 | P2 | **You can't walk away from a guard's strike.** It lands after 0.235 s. Walking covers 1.08 m in that time and you need 1.1 m. Running only works forwards, so backing off always fails. | `Maps.cs:78-86`, `PlayerController.cs:116` | Code, try it |
| GAME-8 | P2 | **Coins barely matter.** The Captain says every coin makes the sword sharper, but 1 to 4 coins do nothing. Even all 15 don't shorten the fight for someone landing full combos. | `BossFight.cs:201`, `243`, `448-462` | Code |
| GAME-9 | P2 | **The boss is over in three combos.** A good player sees each attack once, and his mixed patterns may never appear. | `BossFight.cs:331-340` | Code |
| GAME-10 | P2 | **Running is useless in the boss fight.** The view is locked on him and you can only run forwards, towards him. The README tells players to run out of his leap. | `PlayerController.cs:116`, `BossFight.cs:268` | Code |
| GAME-11 | P2 | **The fight controls are shown once,** on the first try only. The pause menu doesn't list them. | `BossFight.cs:511-523`, `583` | Code |
| GAME-12 | P3 | **No difficulty or assist options.** | whole project | Code |

## 5. Menus and screen layout

| ID | Priority | Issue | Where | Evidence |
|---|---|---|---|---|
| UI-1 | **P1** | **No settings menu.** Players expect volume (music, effects, voices), mouse speed, invert look, field of view, resolution, window mode, quality, vSync and key changes. All of these are fixed in code. | `GameInput.cs:14`, `AudioDirector.cs:21`, `GameManager.cs:163-194`, `PlayerController.cs:26` | Code |
| UI-2 | P2 | **The pause menu is only text.** The mouse cursor appears, but nothing can be clicked. It doesn't list move, run, sword or dodge. | `Hud.cs:374-387` | Code |
| UI-3 | P2 | **Q in the pause menu quits to the title at once,** with no "are you sure?", and the run is lost. | `GameManager.cs:410` | Code |
| UI-4 | P2 | **No way to quit to the desktop** from the pause menu or the results. | `GameManager.cs:406-417` | Code |
| UI-5 | P2 | **Title screen text collides.** "theme: Between Two Worlds" touches "W / S or arrows" at 16:9 and overlaps it at 16:10, which includes Steam Deck and many laptops. | `Hud.cs:365-371` | Seen at 16:9, Code for 16:10 |
| UI-6 | P2 | **The handheld screen is small.** One old-game pixel covers about 1.8 real pixels at 1080p and 1.3 on a Steam Deck. This is the screen that shows where the floor is. Raising it with Tab only adds 26%. | `HandheldConsole.cs:15`, `22` | Test for readability |
| UI-7 | P3 | **Narrow windows cut things off.** At 4:3 the START note covers the title, and bottom messages run off the screen. The window can be any size. | `Hud.cs:78`, `142`, `331`, `345` | Code |
| UI-8 | P3 | **Messages at the top can cover the hearts,** at 16:10 and narrower. | `Hud.cs:185-188`, `244` | Code |
| UI-9 | P3 | **The Captain's health bar is off-centre** under a centred timer. | `Hud.cs:265` | Code |
| UI-10 | P3 | **F11 may come back at the wrong resolution,** and the game never mentions it. | `GameManager.cs:382` | Test |
| UI-11 | P3 | **English only.** The text is spread through the code, and the fonts don't cover many languages. | `Hud.cs`, `BossFight.cs`, `Maps.cs` and others | Code |
| UI-12 | P3 | **Field of view gets very wide on ultrawide screens,** about 120 degrees across at 21:9 and 138 at 32:9, because it is fixed by height. | `PlayerController.cs:26` | Code |

## 6. Controls

| ID | Priority | Issue | Where | Evidence |
|---|---|---|---|---|
| INP-1 | **P1** | **Prompts only ever show keyboard and mouse.** A controller player is never told which button attacks, dodges, runs or raises the handheld. | `Hud.cs:62`, `236`, `366`, `384`, `BossFight.cs:583` | Code |
| INP-2 | **P1** | **A controller can't quit a run or skip rooms.** Those actions are keyboard only. | `GameInput.cs:94-97`, `177-201` | Code |
| INP-3 | P2 | **On the title, a controller's START button selects QUIT,** while the old game on the monitor says "PRESS START". Pressing START then A closes the game. | `GameManager.cs:278`, `GameInput.cs:79-87` | Code |
| INP-4 | P2 | **Mouse speed is fixed,** and fast on a high-DPI mouse: 4,000 counts make a full turn. | `GameInput.cs:14` | Code |
| INP-5 | P2 | **Letters are wrong on some keyboards.** On a French keyboard, pressing Q for "quit" does nothing and A quits instead. "WASD" is wrong too. | `GameInput.cs` | Code |
| INP-6 | P2 | **Unplugging a controller doesn't pause the game.** | whole project | Code |
| INP-7 | P3 | **Run + raise handheld is Shift + Tab,** Steam's default overlay shortcut. | `GameInput.cs:74`, `203` | Test |
| INP-8 | P3 | **Any key skips the intro and the ending,** even Alt or Print Screen. | `GameInput.cs:109-121` | Code |
| INP-9 | P3 | **Older controllers do nothing** if Windows sees them as plain joysticks. | `GameInput.cs:19` | Test |

## 7. Accessibility

| ID | Priority | Issue | Where | Evidence |
|---|---|---|---|---|
| ACC-1 | **P1** | **Strong full-screen flashes with no warning or off switch:** nearly white on every respawn, white when the Captain falls, red on every hit, teal in the intro. Get a photosensitivity check on recorded video. | `GameManager.cs:1067`, `1105`, `BossFight.cs:708`, `IntroDirector.cs:288` | Code, risk needs a test |
| ACC-2 | **P1** | **The picture never stops moving.** Outlines and pencil marks jump 8 times a second, and paper panels 7 times. Head bob, camera roll, shake and zoom are always on. There is no "reduce motion" option. | `SketchCamera.cs:10`, `Boil.cs:8`, `PlayerController.cs:153-176` | Code |
| ACC-3 | P2 | **Guards' shouts have no subtitles** ("HALT!", "Stop right there!"). | `GameManager.cs:713-727` | Code |
| ACC-4 | P2 | **The Captain's dialogue box shakes while you read it.** | `Hud.cs:666-668` | Code |
| ACC-5 | P2 | **Danger areas in the fight are faint red on beige,** with no colour-blind option. | `BossFight.cs:855`, `875` | Test |
| ACC-6 | P3 | **Running must be held and the combo needs repeated clicks.** There is no toggle. | `GameInput.cs:68-77` | Code |

## 8. Sound

| ID | Priority | Issue | Where | Evidence |
|---|---|---|---|---|
| AUD-1 | P2 | **The eight music layers may start out of time and stay that way.** The start time is set 0.15 s ahead, and only then are 41 MB of music files loaded. On a slow disk some layers could miss it. Load everything first, then set the time. | `AudioDirector.cs:55-71` | Code, test on a slow disk |
| AUD-2 | P2 | **Starting the music may freeze the game briefly** as you enter room 1, for the same reason. | `AudioDirector.cs:46-51`, `Assets/Editor/ProjectTools.cs` | Test |
| AUD-3 | P2 | **All 66 sound files are uncompressed, 44 MB in total.** The effects could be compressed. The music needs care to keep its loops clean. | `Assets/Editor/ProjectTools.cs` | Code |
| AUD-4 | P2 | **Unplugging headphones may stop the music** for the rest of the run. | `AudioDirector.cs` | Test |
| AUD-5 | P2 | **Room 5's warning tick is probably too quiet** under the music, although the note tells you to listen for it. | `GameManager.cs:914` | Test |
| AUD-6 | P3 | **Loud moments may distort.** There is no mixer or limiter. | `AudioDirector.cs` | Test |
| AUD-7 | P3 | **When all 12 effect slots are busy, the first one is always cut off,** even if it is important. | `AudioDirector.cs:120-124` | Code |
| AUD-8 | P3 | **Music layers may drift apart when the fight speeds the music up.** | `AudioDirector.cs:114` | Test |
| AUD-9 | P3 | **Teleporting may cause pitch blips,** because Doppler is on for 3D sounds. | `AudioDirector.cs:137-150` | Test |

## 9. Performance

| ID | Priority | Issue | Where | Evidence |
|---|---|---|---|---|
| PERF-1 | **P1** | **No numbers from a real Windows build or a weak PC, and no target.** Agree a frame rate and a minimum PC, then measure a build. | - | Measured in the Editor only |
| PERF-2 | P2 | **Launch freezes for at least 1.6 s with no loading screen.** About 1.2 s is drawing some 30 textures in code. They come out the same every time, so they could be saved as files. The rest is building all six rooms, the interface, the intro and the boss in one frame. | `TexLib.cs:14`, `GameManager.cs:167-244` | Measured |
| PERF-3 | P2 | **Nothing is batched.** The rooms alone are about 1,900 separate objects. Static batching is on, but doesn't apply to objects made at runtime. Dynamic batching is off and nothing uses GPU instancing. | `World3D.cs` | Measured: about 460 draw calls |
| PERF-4 | P2 | **The world is drawn several times per frame:** colour, depth and normals for the outlines, and shadows. This multiplies PERF-3. Distant rooms aren't hidden. | `SketchCamera.cs:20`, `World3D.cs` | Code |
| PERF-5 | P2 | **The sketch effect reads textures 37 times per pixel,** always at full resolution. Fine on an RTX 3050 (1.3 ms), but integrated graphics and 4K are untested. | `Assets/Resources/Shaders/SketchPost.shader` | Measured on one GPU |
| PERF-6 | P2 | **Graphics quality is fixed at high.** Very high shadows and vSync are forced at start, so weak PCs can't turn anything down. The 120 fps cap has no effect while vSync is on. | `GameManager.cs:163-164`, `190-194` | Code |
| PERF-7 | P2 | **The fight hitches for 44 ms when the Captain breaks apart.** Six pieces with physics are created in one frame. Prepare them in advance. | `BossFight.cs:711`, `GuardRig.cs` | Measured once |
| PERF-8 | P2 | **Returning to the title freezes for about 0.5 s,** because the whole world is thrown away and rebuilt. | `GameManager.cs:441-446` | Measured |
| PERF-9 | P3 | **The handheld picture is redrawn and uploaded every frame,** even when paused or hidden in the boss fight. It also creates text strings each time. Cheap (0.6 ms or less), but wasted. | `GameManager.cs:429`, `PixelGame.cs`, `PixelScreen.cs` | Measured |
| PERF-10 | P3 | **Small steady garbage,** about 1.4 KB per frame, plus a route search every 0.35 s in room 1. | `PixelGame.cs:240`, `273`, `GameManager.cs:957-978` | Measured |
| PERF-11 | P3 | **Keys, gates and guards are animated in all six rooms every frame,** not just nearby ones. | `World3D.cs:455-537` | Code |
| PERF-12 | P3 | **Every room scans all 143 tiles each frame,** and the boss ending looks up each piece's physics body every frame. | `GameManager.cs:891-936`, `BossFight.cs:466-473` | Code |
| PERF-13 | P3 | **Generated textures are uncompressed and kept twice in memory.** | `TexLib.cs`, `Doodle.cs` | Code |
| PERF-14 | P3 | **Resizing the window leaves old render textures behind.** Their video memory is released, but the objects are never destroyed. | `Hud.cs:431-432` | Code |
| PERF-15 | P3 | **Materials, textures and meshes made in code are never cleaned up.** Check memory after returning to the title ten times. | several files | Test |

## 10. Graphics

| ID | Priority | Issue | Where | Evidence |
|---|---|---|---|---|
| GFX-1 | P2 | **No anti-aliasing,** so thin lines shimmer at 1080p and below. | `PlayerController.cs:50`, `Hud.cs:432` | Code |
| GFX-2 | P3 | **Anti-aliasing can't simply be switched on.** The outline shader doesn't handle the flipped image this can cause on Windows. | `Assets/Resources/Shaders/SketchPost.shader` | Test |
| GFX-3 | P3 | **Half-faded objects keep full shadows and outlines,** such as planks appearing and fake walls. | `Assets/Resources/Shaders/Sketch.shader:86-91`, `146-166` | Code, check the look |
| GFX-4 | P3 | **Outlines look too thick on small screens.** They stop scaling below 900 lines, which affects Steam Deck. | `SketchCamera.cs:33` | Code |
| GFX-5 | P3 | **Shaders are found by name with no error if one is missing.** Moving them could break only the build, not the Editor. | `TexLib.cs:528`, `543`, `SketchCamera.cs:22` | Code |
| GFX-6 | P3 | **One shader handles every solid object, including the fading ones.** This can stop the graphics card from skipping hidden pixels early. | `Assets/Resources/Shaders/Sketch.shader:86-105` | Test |

## 11. Moving to URP

We use the Built-in Render Pipeline. [Unity is deprecating it from Unity 6.5](https://unity.com/topics/render-pipelines-strategy-for-2026), so this isn't urgent on 6000.3, but it matters if the game will be updated for years. Unity's converter [doesn't convert custom shaders](https://docs.unity3d.com/Manual/urp/migrating-from-birp-workflow.html), and our whole look is custom shaders.

| ID | What blocks the move | Where |
|---|---|---|
| URP-1 | The sketch effect uses `OnRenderImage`, which URP doesn't call. It needs a renderer feature. | `SketchCamera.cs:30-46` |
| URP-2 | The outlines read Built-in's combined depth and normals texture. URP has two separate ones, so the outline settings need tuning again. | `SketchPost.shader:19`, `27-28`, `47` |
| URP-3 | The main shader uses Built-in lighting and shadow code. It needs a rewrite, plus new depth and normals passes. | `Sketch.shader` |
| URP-4 | The type of line (ink, pencil or none) is hidden in the picture's alpha channel. URP needs a colour target that keeps alpha. | `Sketch.shader:141`, `SketchPost.shader:56-60` |
| URP-5 | Shadow settings in code would stop working. They live in the URP asset instead. | `GameManager.cs:190-194` |
| URP-6 | The two small shaders (decals and 3D text) may still draw, but need checking. | `Decal.shader`, `WorldText.shader` |
| URP-7 | None of our shaders is set up for the SRP Batcher, which would be the main speed gain. | all shaders, `World3D.cs:742-749` |
| URP-8 | The camera set-up (screen camera, render texture, interface, handheld copy) needs testing again. | `GameManager.cs:173-179`, `Hud.cs:432-436`, `HandheldConsole.cs:268` |
| URP-9 | Models are imported with Built-in materials. | `Assets/Editor/ProjectTools.cs` |
| URP-10 | The URP package isn't installed. | `Packages/manifest.json` |

## 12. Project settings and builds

| ID | Priority | Issue | Evidence |
|---|---|---|---|
| SET-1 | **P1** | **No game icon.** Players see the Unity icon on the .exe and the taskbar. | Code |
| SET-2 | **P1** | **Finish the company name and ID before adding saves.** They are `RemasterTeam` and `com.DefaultCompany.3D-Project`. The company name sets where saves go, so changing it later would lose them. | Code |
| SET-3 | P2 | **The version is 0.1 and never shown,** so a bug report can't be matched to a build. | Code |
| SET-4 | P2 | **No crash reporting.** We won't hear about crashes. | Code |
| SET-5 | P2 | **The build script overwrites Player Settings each time,** including the splash logo and "run in background". Change the script as well as the settings. | Code |
| SET-6 | P2 | **Test switches work in the public build:** `-autopilot`, `-skipintro`, `-room` and `-shots`. | Code |
| SET-7 | P2 | **The build needs its whole folder.** `Remaster.exe` on its own fails with "UnityPlayer.dll was not found". Always share the zip. | Measured |
| SET-8 | P2 | **Only some of our PCs can make a build.** On one PC with Unity 6000.6.6f1, Windows builds hang. | Measured |
| SET-9 | P3 | **Windows builds use Mono.** IL2CPP is usually faster and harder to decompile, but needs its own test pass. | Code |
| SET-10 | P3 | **Unused files ship in the game:** 4 models (`barrel`, `crate`, `rubble`, `placeholder_cube`) and 4 sounds (`page_flip`, `note`, `laser_old`, `laser_fire`). Everything in `Resources` is included. The models also bring Built-in materials we never draw. | Code |
| SET-11 | P3 | **Unused Unity modules are enabled,** such as vehicles, cloth, terrain, VR and video. | Code |
| SET-12 | P3 | **Two copies of the game can run at once.** | Code |
| SET-13 | P3 | **Only the Unity logo shows at start,** not ours. | Code |
| SET-14 | P3 | **The graphics API isn't fixed for Windows,** so a Unity upgrade could change it without us noticing. | Code |

## 13. Code, tests and repository

| ID | Priority | Issue | Evidence |
|---|---|---|---|
| TEST-1 | P2 | **No automated tests and nothing that checks each push.** | Code |
| TEST-2 | P2 | **The self-playing test skips the risky parts.** It can't be hurt by the Captain, and never tries pausing, skipping or restarting, which is where several of the bugs above are. | Code |
| TEST-3 | P2 | **The build doesn't check the maps first.** `MapValidator.RunAll()` exists but has to be run by hand. | Code |
| DEV-1 | P2 | **Agree on one Unity version.** The project is on 6000.3.26f1. Opening it in 6000.6.6f1 changes over 30 files. Don't commit those by accident. | Measured |
| DEV-2 | P2 | **Two scripts do too much:** `GameManager.cs` (1,327 lines) and `BossFight.cs` (1,200 lines). | Code |
| DEV-3 | P2 | **`tools/pt.sh` only works on one person's PC.** Its folder paths are hard-coded. | Code |
| DEV-4 | P2 | **Big files are stored in plain Git.** Each new version of the music adds about 20 MB for good. Use Git LFS. | Code |
| DEV-5 | P3 | **Code for removed features is still there:** lasers, the deleting floor and the plank maze. A few functions and fields are never used either, such as `GameInput.F1Pressed` and `Props.SetYawFix`. | Code |
| DEV-6 | P3 | **Repeated code has drifted apart.** `StartGame` and `JumpToRoom` do the same job differently (see BUG-16). There are also three route searches and two near-identical hit functions. | Code |
| DEV-7 | P3 | **Game balance numbers are scattered through the code,** so changing one means editing scripts. | Code |
| DEV-8 | P3 | **Mixed line endings and no `.gitattributes`,** which causes messy diffs and conflicts. | Code |
| DEV-9 | P3 | **Files that don't belong:** `Assets/_Recovery`, `SampleScene.unity`, the unused input actions file and an empty `Tex` folder entry. `docs` also holds about 9 MB of jam screenshots and our pitch notes. | Code |
| DEV-10 | P3 | **Old branches are still on GitHub:** `guards-and-keys` and `handheld-device` are both merged. No release is tagged. | Code |
| DEV-11 | P3 | **The Python tools don't list the versions they need,** so we might not get the same audio again. | Code |
| DEV-12 | P3 | **`tools/audio_manifest.md` is out of date.** It misses the 11 voice files and describes features we removed. | Code |

## 14. Tests that would settle the open questions

1. Make a Windows build and measure room 1, room 4 and the boss fight. Do it again on a laptop without a gaming GPU.
2. Start the game cold from a slow disk and listen to the music as you enter room 1 (AUD-1, AUD-2).
3. Play on a Steam Deck or at 1280x800. Can you read the handheld? (UI-6)
4. Play the whole game with only a controller (INP-1 to INP-3).
5. Unplug headphones, then a controller, in the middle of a run (AUD-4, INP-6).
6. Walk backwards out of the boss fight (BUG-1), and fight from the doorway (BUG-4).
7. Record every flash and run a photosensitivity check (ACC-1).
8. Return to the title ten times and compare memory (PERF-15).
9. Watch three people who have never seen the game play it without helping them.

## 15. Checked, and not a problem

- Hit-stop, pausing and skipping rooms put the game speed back correctly.
- Using up all the planks in room 1 doesn't trap you. The room resets and you keep the key.
- N, P and R during the boss scene give you control back.
- Falling always brings you back, and guards don't knock you into a pit.
- The game played itself from room 1 to room 5 without losing a heart, and beat the Captain in a separate run.
- No passwords, keys or tokens were found in the repository.
- The `ArgumentOutOfRangeException` from `UnityEditor.Search` in Unity 6000.6.6f1 is Unity's own, not ours.
