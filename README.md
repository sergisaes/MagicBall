<h1 align="center">Magic Ball</h1>

<p align="center">
  A 3D block-breaker arcade game built in Unity — bounce the ball, clear the blocks, grab power-ups.
</p>

---

> **About this repository.** This is a **code showcase** of the gameplay scripts of Magic Ball, a
> university project **co-developed with [@marcessi](https://github.com/marcessi)**. It contains only
> the C# source we wrote; the original project's Unity Asset Store packages (art, UI kits, tilemap
> tools, prefabs) are intentionally excluded because their licenses don't allow redistribution — so
> this repo won't build as-is, it's here to show the code.

## The game

A block-breaker (Breakout/Arkanoid-style) game: a paddle at the bottom, a ball that bounces around,
and a grid of blocks to destroy — with power-ups, shooting, multiple levels and a full menu flow.

## What's in the code

| Area | Scripts |
|------|---------|
| **Core loop** | `GameManager`, `LevelGenerator`, `LimitController` |
| **Ball & paddle** | `BallController`, `PalletController`, `CameraController` |
| **Blocks** | `BlockController`, `BlockAnimation` |
| **Power-ups & combat** | `PowerUpController`, `BulletController`, `GodModeController` |
| **UI & audio** | `MenuController`, `GameOverPanelController`, `GameOverButton`, `AudioManager` |

## Stack

Unity · C#

## Credits

Co-developed with [@marcessi](https://github.com/marcessi). Third-party Unity Asset Store content
used in the full project is not included here.
