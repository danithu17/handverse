# HANDVERSE

Hand-controlled 3D universe exploration and creator project.

## Current source and release process

The project source is provided as a Windows/Electron build source archive. See [RELEASE-UPLOAD-GUIDE.md](RELEASE-UPLOAD-GUIDE.md) for the one-time binary archive upload and automated Windows installer release steps.

**Important:** no compiled installer is published yet. The first GitHub Actions Windows build must complete successfully before a Release is available.

## Build workflow

- Workflow: [Build HANDVERSE Windows installer and publish release](.github/workflows/windows-release.yml)
- Build target: Windows x64 NSIS installer
- Runtime: Electron + Three.js + MediaPipe + Cannon-es
- Release channel: GitHub Pre-release until webcam, offline and target-hardware tests are completed

## Project notes

This is an actively developed prototype. Feature implementation does not imply verification on the target laptop. See the source archive and release build logs for exact behavior and limitations.

## License

No license is currently granted unless a LICENSE file is added. All rights reserved by default.
