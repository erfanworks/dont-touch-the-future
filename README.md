# DON'T TOUCH THE FUTURE

**Your past is chasing you. A minimalist arcade game built with Flutter and the Flame engine.**

<p>
  <img src="https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white" alt="Flutter" />
  <img src="https://img.shields.io/badge/Dart-0175C2?style=for-the-badge&logo=dart&logoColor=white" alt="Dart" />
  <img src="https://img.shields.io/badge/Flame-FF7043?style=for-the-badge&logo=flutter&logoColor=white" alt="Flame" />
  <img src="https://img.shields.io/badge/License-MIT-green?style=for-the-badge" alt="MIT License" />
</p>

## Overview

DON'T TOUCH THE FUTURE is a minimalist arcade game. I built it with Flutter and Flame. An echo of your past self copies your moves from 3 seconds ago. If you touch it, the run ends. You dodge obstacles, collect shards, and try to stay ahead of yourself as the game gets faster.

## Gameplay

- **Future Echo mechanic** - your movement history is recorded in a ring buffer and replayed as an exact, interpolated 3-second echo that chases you
- **Shards and scoring** - collect shards to build your score while surviving longer runs
- **Escalating difficulty** - difficulty phases tighten spawn rates and speed as you progress
- **Safe spawning** - a spawn manager makes sure obstacles never appear in impossible positions
- **Persistent stats** - best score/time, games played, and shards collected are saved between sessions
- **HUD and overlays** - in-game HUD, pause, and game-over flows

## Engineering Highlights

- **Pure-Dart game core** - `GameSession` (clock, player, echo, shards, obstacles, scoring, state) is engine-independent and unit-testable
- **MovementHistory ring buffer** - efficient fixed-size history with interpolation for smooth echo playback
- **Circle collisions** - lightweight, predictable collision detection suited to the minimalist art style
- **Clean layering** - game logic separated from Flame rendering and Flutter UI overlays

## Tech Stack

| Area | Technology |
| :--- | :--- |
| Framework | Flutter (Dart) |
| Game engine | Flame |
| Audio | flame_audio |
| Persistence | SharedPreferences |
| Testing | flutter_test (pure-Dart core) |

## Project Structure

```
lib/
  app/       App shell and game widget wiring
  core/      Game core: session, history, spawning, collisions, scoring
  features/  Gameplay features and overlays (HUD, pause, game over)
  shared/    Shared models and helpers
  utils/     Utilities
assets/
  audio/     Sound effects
  icon/      App icon assets
```

## Getting Started

```bash
git clone https://github.com/erfanworks/dont-touch-the-future.git
cd dont-touch-the-future
flutter pub get
flutter analyze && flutter test
flutter run
```

## Status

The core game is done. The echo mechanic, difficulty phases, spawning, collisions, saved stats, and HUD, pause, and game-over screens all work. The visuals are plain for now. Visual polish comes next.

## License

This project is licensed under the MIT License - see [LICENSE](LICENSE) for details.

## Developer

I built this game. I'm [Md. Erfan Hasnat](https://github.com/erfanworks), a Flutter developer for iOS and Android apps.
Portfolio: https://shawon-flutter.vercel.app
