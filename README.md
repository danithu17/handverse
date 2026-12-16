# HANDVERSE

A webcam hand-controlled 3D universe exploration and builder prototype.

> **Status:** experimental source release. A compiled Windows installer has not yet been produced or hardware-verified. Do not treat this repository as a tested production game.

## Project goals

- Four explorable 3D environments: Cosmic, Sci-Fi, Abstract and Realistic.
- First-person movement and object interaction.
- Universe building tools.
- Optional webcam hand tracking.
- Electron desktop packaging for Windows.

## Build status

The current delivery includes source/build configuration and CI automation. GitHub Actions can produce a Windows installer when dependencies are available. The installer must be downloaded from a successful workflow/release; this repository does not claim a prebuilt installer until one is attached.

## Requirements

- Windows 10/11 x64 for the Windows build.
- Node.js 22.12+ and npm.
- Internet access for the initial dependency install unless all dependencies and models are bundled.
- Webcam for hand-tracking features.

## Build on Windows

1. Clone this repository.
2. Run `npm ci`.
3. Run `npm run dist` (or the provided Windows build script).
4. Find the installer under `dist/`.

Check the exact scripts in `package.json` before running. Use the build log and SHA-256 checksum when sharing a build.

## Verification policy

- Static source checks are not proof of runtime correctness.
- Webcam gesture operation must be tested with a real camera.
- WebGL worlds and FPS must be measured on the target computer.
- Offline functionality must be tested after installation with the network disconnected.

See [docs/](docs/) and [Releases](../../releases) for reports and packaged builds.
