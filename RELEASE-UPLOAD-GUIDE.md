# HANDVERSE Windows Release

Repository: https://github.com/danithu17/handverse

## One-time source archive upload

The GitHub connector can commit text files, but it cannot upload a binary ZIP or attach a binary release asset directly. Upload the provided source archive once using the GitHub web interface:

1. Download `HANDVERSE-REPOSITORY-SOURCE.zip` from the ChatGPT conversation.
2. Open this repository and create a folder named `release` (or use Add file → Upload files and enter the path).
3. Upload the file as `release/HANDVERSE-REPOSITORY-SOURCE.zip`.
4. Commit the upload to `main`.

Expected SHA256:

```
1da212244a9b4786a745cdff0e06ae3d572c5e5e5ca597086dd4c9fb1e48c955
```

The workflow checks this hash before extracting or building anything.

## Build and publish

Uploading that exact archive to `main` automatically triggers:

`.github/workflows/windows-release.yml`

It will:
- run on a GitHub-hosted Windows machine;
- install Node.js 22 dependencies;
- prepare local runtime assets;
- build the Electron NSIS installer;
- verify the generated EXE and create SHA256/BUILD-INFO files;
- upload a workflow artifact;
- publish a GitHub prerelease called `HANDVERSE v7.0.0` with the installer attached.

You can also run it manually from **Actions → Build HANDVERSE Windows installer and publish release → Run workflow**. Enter a release tag such as `v7.0.0`.

## Important status

A compiled EXE has not been created in the ChatGPT environment. The Release is not published yet. It is published only if the GitHub Actions Windows build completes successfully. Check the Actions run logs if it fails.

The release is marked **Pre-release** because webcam, target-laptop FPS, offline operation and installer/uninstaller behavior still need real-machine verification.
