# The Tomotoru Revival Project

We preserve the Android edition of **Tomotoru** (*Hello Kitty Happy Life*), originally released by CyberStep, and work to make it playable again.

[Project website](https://bringbacktomotoru.github.io/) · [Android releases](https://github.com/bringbacktomotoru/builds/releases) · [Preserved game files](https://github.com/bringbacktomotoru/game)

## Play Tomotoru

Get both revival editions from the [v0.3.0 Android release](https://github.com/bringbacktomotoru/builds/releases/tag/v0.3.0).

- **Offline APK:** The server is built into the app. You can play without Internet or a separate server. Progress is saved on your device.
- **Official Online APK:** The app connects over the Internet to the server run by this project's maintainer. The server must be available to play, and your progress is saved there.

The [v0.0.1 archive](https://github.com/bringbacktomotoru/builds/releases/tag/v0.0.1) contains the unmodified original APK. It is neither revival edition.

## Repositories

| Repository | What it does |
| --- | --- |
| [**builds**](https://github.com/bringbacktomotoru/builds) | APK downloads, archival base assets, and the build and release workflows. Start here if you want to play. |
| [**game**](https://github.com/bringbacktomotoru/game) | Preserved Android client code, resources, and metadata. |
| [**tools**](https://github.com/bringbacktomotoru/tools) | APK builder, asset and bytecode tools, and integration tests. |
| [**server**](https://github.com/bringbacktomotoru/server) | Tomoserver, the JavaScript backend for online APKs. Run it locally with `online-test` or host your own server and build a custom APK. |
| [**offline**](https://github.com/bringbacktomotoru/offline) | Tomoffline, the Java server bundled into offline APKs. It serves assets and saves progress on the device, so no separate server is needed. |

## How development fits together

The repositories have separate responsibilities and histories. Changes are made and reviewed in the repository that owns the code. When a change crosses a repository boundary, test the client, builder, and affected server together.

Each run in `builds` resolves the current `tools/main` and `offline/main` once, verifies the archived base APK, and builds every variant from that source snapshot. Artifacts and published releases record both source SHAs in `source-revisions.txt`. The `offline` submodule pin in `tools` still provides a reproducible starting point for local tools checkouts.

After CI passes on `main`, `tools`, `offline`, and `server` notify `builds` using the `upstream-changed` event with `repo` and `sha` in its payload. Those fields identify what triggered the run; the source manifest identifies what was actually compiled. Tomoserver runs separately and is not bundled into the online APK. See the [build workflow setup](https://github.com/bringbacktomotoru/builds#readme) for credentials and configuration.

## Builds, snapshots, and releases

- Pull requests and `main` changes should run checks/builds to catch integration problems. These continuous builds are for validation; downloadable workflow artifacts are temporary and are not a versioned release.
- A manual build can produce APK artifacts without publishing them. Use these for testing or inspection, not as a guarantee of a durable download.
- `tools` and `offline` releases are source snapshots of those repositories. They are not the distributable Android APK releases.
- APK releases belong to `builds` and are published from a tested commit by pushing a version tag (`v*`). A tag identifies the release source; release publication is distinct from continuous integration and from upstream dispatches.

## Where progress is saved

Persistence depends on the edition and server runtime; the project does not promise that all progress is durable or backed up:

- **Offline APK:** saves are in the app's private storage on the device. They are local to that installation/device; uninstalling the app can remove them.
- **Official Online APK:** progress is stored by the maintainer's server. Availability and retention depend on that service.
- **Self-hosted server:** the standalone Node.js adapter stores player state in memory, so it resets on restart. The Cloudflare Worker and Pages adapters use D1 when configured; their persistence depends on the operator's D1 setup and retention.

For technical setup and current implementation details, use each repository's README and wiki. The project does not claim cloud backup, cross-device sync, or indefinite retention unless the specific server operator provides it.
