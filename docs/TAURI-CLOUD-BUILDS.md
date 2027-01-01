# Tauri cloud builds for Genstrio

Genstrio keeps its existing Vite/TypeScript application and runs it inside Tauri 2. GitHub Actions compiles the native packages; a Windows development PC does not need Android Studio, the Android SDK, Rust, Xcode, or a Mac just to edit the web application.

## Development on Windows

Install Git, Node.js 22, and an editor. Clone the repository and install dependencies:

```powershell
git clone https://github.com/cachy-code/Genstrio-Desktop.git
cd Genstrio-Desktop
npm ci
npm run dev
```

The browser app continues to work as before. To run a local Tauri desktop build, install the Rust toolchain and the Windows C++ build prerequisites, then use:

```powershell
npx --yes @tauri-apps/cli@^2 dev
npx --yes @tauri-apps/cli@^2 build
```

## Cloud CI

The `.github/workflows/tauri-ci.yml` workflow runs type-checking, tests, and the web build on pushes to `main`, pull requests, and manual dispatch.

## Cloud release builds

Create and push a version tag:

```powershell
git tag v1.5.0
git push origin v1.5.0
```

The `.github/workflows/tauri-release.yml` workflow creates a draft GitHub Release, then builds:

- Windows installers on `windows-latest`.
- macOS bundles on `macos-latest`.
- Android APK and AAB packages on `ubuntu-latest`.

The Android job installs Java, the Android SDK, Android NDK, and the Rust Android target, then generates the Tauri Android project before compiling. This keeps generated Android/Gradle files out of the source tree.

When every job succeeds, review the assets in the draft GitHub Release and publish it manually.

## Signing and distribution

These first cloud builds are not configured with private signing credentials. Android store distribution requires a properly signed AAB and a Play Console account. macOS distribution outside the App Store may require Apple Developer signing and notarization. Add credentials later as GitHub Actions secrets; never commit keystores, certificates, or passwords.

## Important current scope

This change adds the Tauri shell and cloud build pipeline. It does not yet convert Genstrio's browser download/import flows to native Tauri file dialogs, and it does not prove that the CAD worker and WebGL viewer behave correctly on every Android device. Those need follow-up implementation and device testing.
