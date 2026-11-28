# Astratomic
[![Astratomic Discord](https://img.shields.io/discord/1576111283055370342?label=Astratomic&logo=discord&logoColor=white&color=5865F2)](https://discord.gg/G4U5dt2SmR)
[![Spicy Lobster Discord](https://img.shields.io/discord/865004050357682246?label=Spicy%20Lobster&logo=discord&logoColor=white&color=5865F2)](https://discord.gg/JFhxYBvxR8)
[![Ko-fi](https://img.shields.io/badge/Ko--fi-Support-FF5E5B?logo=ko-fi&logoColor=white)](https://ko-fi.com/astratomic)

[![Astratomic Screenshot](https://github.com/user-attachments/assets/1ff64420-59f9-44dd-a478-06613616d54b)](https://www.youtube.com/@astratomic)

*Click the image to watch gameplay clips on YouTube*

Astratomic is a survival game that draws inspiration from the likes of Noita and Starbound.
Powered by a similar engine as Noita, made from scratch with Rust.

## Where to play it
> **Note:** The current release is the older Bevy prototype (before the Bones rewrite and new physics), but soon the current version will be added.

- Go to our latest release page https://github.com/spicylobstergames/astratomic/releases
- Download the zip for your platform, unzip it and run the executable, it's that simple!

## Controls
- You can walk with WASD and jump with Space. While in the air, press Space again to activate your jetpack!
- Left Mouse button to pull atoms, Right Mouse button to push atoms.
- Press 1-9 to select the atom you can push.
- Mouse wheel to zoom in/out.

## Current State and Goals

Right now the engine is going through a rewrite from Bevy to [Bones](https://github.com/fishfolk/bones/), with the wgpu Bones renderer I implemented. The goal is to support mods and multiplayer, since Bones was made with these things in mind! The current state is actually nice but I want to clean it up and organize everything before committing to this repo and adding a public build.

**We currently implemented:**
  - Chunk system
  - Smart updating of only what's needed
  - Multithreaded sand simulation
  - GPU rendering optimizations of the sim
  - AABB colliders for the player and mobs
  - Player with special gun to push and pull atoms, and also a jetpack
  - Bigger map, with saving/loading
  - More types of atoms! Like lava, acid, seeds, ...
  - Rapier2d rigidbodies (with simulated pixels) for collapsing terrain and throwable objects!
  - Procedurally generated worlds

**What's next:**
  - Lighting
  - Proper survival game mode
  - Procedural Animations
  
In the bigger picture we also aim to achieve intergalactic travel like Starbound, procedurally generated animations inspired by Rain World, all the cool mechanics you see in Noita, plus multiplayer and modding.

## Licensing

In the future we aim to separate the engine code from the game code, making the former licensed under Apache v2.0 and the latter under PolyForm NonCommercial v1.0.

### Contributor License Agreement

Independent contributions (i.e. individual pull requests) from anyone other than 'Isaac Turci @Zac8668' are dual-licensed as [Polyform NonCommercial](https://polyformproject.org/licenses/noncommercial/1.0.0/) (granted to Spicy Lobster & Isaac Turci as the _licensor_) and [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0), meaning all independent contributors retain ownership of their own contributions, albeit non-exclusively.

More specifics soon to come in [CONTRIBUTING.md](/CONTRIBUTING.md).

### Assets

The player assets are from Penzilla, https://penzilla.itch.io/protagonist-character.
