# REMASTER: where we need your help

REMASTER is a first-person puzzle game for Windows with a short boss fight at the end. We made it in a weekend game jam and now want to release it publicly. Every room, texture and menu is created in code when the game starts.

- **Unity:** 6000.3.26f1, Built-in Render Pipeline, gamma colour space
- **Project:** https://github.com/Mohammad-Umar7/Remaster (branch `main`)
- **To run it:** open `Assets/Scenes/Main.unity` and press Play. Press **B** to jump to the boss.

## What we measured

These are short runs **in the Unity Editor** (6000.6.6f1) on an RTX 3050 laptop, with a 2560x1440 game view. We haven't profiled a Windows build or a weaker PC yet.

| What | Result |
|---|---|
| Room 1, whole frame | 9.2 ms typical, 12.0 ms at the 95th percentile |
| GPU time per frame | about 3.9 ms |
| CPU time in `Camera.Render` | about 3.1 ms |
| Draw calls | about 460, with about 2,100 renderers in the scene |
| Building the game, as at launch | one frozen frame of about 1.6 s |
| Boss breaking apart | one 44 ms frame |

## The five things we need help with

### 1. Too many separate objects
The world is built at runtime from about 1,900 small pieces. Static batching doesn't apply to them, dynamic batching is off, and we don't use GPU instancing. The scene is also drawn again for depth and normals, and for shadows.

**Our question:** should we combine meshes after building, use instancing, or bake the rooms into scenes?

*Code: `World3D.cs`, `SketchCamera.cs:20`*

### 2. The sketch effect on weaker GPUs
Our full-screen outline and hatching pass reads textures 37 times per pixel, always at full resolution. It takes about 1.3 ms on the RTX 3050. Integrated graphics and 4K are untested.

**Our question:** how can we make it cheaper without losing the hand-drawn look?

*Code: `Assets/Resources/Shaders/SketchPost.shader`*

### 3. The freeze at launch
About 1.2 s of the 1.6 s goes on drawing some 30 textures pixel by pixel in C#. They come out the same every time. The rest is building all six rooms, the menus and the boss in one frame.

**Our question:** should we bake all of this into assets, or keep it in code and spread it out with jobs or async loading?

*Code: `TexLib.cs:14`, `GameManager.cs:167-244`*

### 4. Built-in or URP
The whole look depends on two custom shaders, `OnRenderImage` and the combined depth and normals texture. Unity is deprecating the Built-in pipeline from 6.5.

**Our question:** should we move before release, after it, or not at all? If we move, what is the safest way to carry the shaders over?

*Code: `Sketch.shader`, `SketchPost.shader`, `SketchCamera.cs:30-46`*

### 5. Measuring it properly
We have no target frame rate, no minimum PC and no repeatable test. The game can play itself when started with `-autopilot`.

**Our question:** what should we aim for, and how do we turn that into a performance test we can run on every build?

*Code: `Autopilot.cs`, `Boot.cs`*

## Two smaller ones, if there is time

- **Boss hitch:** the 44 ms frame comes when six physics pieces are created at once. Is preparing them in advance enough? *(`BossFight.cs:712`, `GuardRig.cs`)*
- **Music sync:** eight music layers must start together, but we set the start time before loading 41 MB of audio. We think some layers could start late on a slow disk. What is the right way to load and start them? *(`AudioDirector.cs:55-71`)*

## What we would like at the end

1. A clear order: what to fix first, and what to leave alone.
2. An example fix for number 1 or 2 that we can copy to the rest of the game.
3. A yes or no on URP, with the reasons.

We are handling bugs, menus, controls, game design and store work ourselves. The complete list is in [ISSUES.md](https://github.com/Mohammad-Umar7/Remaster/blob/issues-needed-help-with/ISSUES.md) if you want the background.
