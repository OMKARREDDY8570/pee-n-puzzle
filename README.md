# Bush League 💀

A ridiculous, offline stickman physics puzzle. Adjust angle, posture and pressure to land a stream on each cartoon bush. Built as a lightweight Android WebView game.

## Build

GitHub Actions builds a debug APK on every push to `main`. Download it from the latest successful workflow run under **Actions → Build Android APK → Artifacts**.

For local build: `gradle assembleDebug` (JDK 17 + Android SDK 35).

## Status

Prototype v0.1.0. Core gameplay first; ads, in-app purchases and Play Store signing are intentionally not included yet.

## Controls

- Angle: changes launch direction.
- Posture: adjusts launch origin.
- Pressure: changes projectile speed.
- Hit the target to unlock the next level.
