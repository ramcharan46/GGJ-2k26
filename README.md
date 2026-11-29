# GGJ 2k26

A 2D Unity game jam project with a title screen, tutorial dialogue, spirit encounters, and mask-based health.

## Open in Unity

1. Install Unity Hub and Unity Editor **6000.3.6f1**, as pinned in [ProjectVersion.txt](ProjectSettings/ProjectVersion.txt).
2. Clone the repository and add its root folder as a project in Unity Hub.
3. Open the project and allow Unity to import assets and resolve [package dependencies](Packages/manifest.json).
4. Open **Title** from [Assets/Scenes](Assets/Scenes) and enter Play mode.

## Play and explore

Start from **Title** to follow the opening flow. Open **Tutorial** to preview the guided interactions or **Main Game** to inspect the primary level. Movement reads the horizontal and vertical axes. Left Shift triggers a dash when it is available and the character is moving.

## Project layout

- [Assets/Scenes](Assets/Scenes) contains Title, Loading, Tutorial and Main Game.
- [Dialogue scripts](Assets/Scripts) and [dialogue assets](Assets/Dialogues) handle the tutorial and encounters. [Spirits](Assets/Scripts/Spirits) contains interaction scripts.
- [Player](Assets/Scripts/Player) contains damage handling, mask health and related UI. Tilemaps, sprites, animation and audio assets are under [Assets](Assets).
- The package manifest includes URP, Cinemachine, 2D Tilemap and Pixel Perfect.

The checked-in scene list references `Assets/Scenes/Test.unity`, which is missing from the checkout. Remove that scene entry from the local build profile if Unity flags it.

## Build

Open **File → Build Profiles**, select an installed platform module, and check the scene list before building. Use the start scene above for an end-to-end playthrough.
