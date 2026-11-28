# The Tomotoru Revival Project

We preserve the Android edition of **Tomotoru** (*Hello Kitty Happy Life*), originally released by CyberStep, and work to make it playable again.

[Project website](https://bringbacktomotoru.github.io/) · [Android releases](https://github.com/bringbacktomotoru/builds/releases) · [Technical wiki](https://github.com/bringbacktomotoru/game/wiki)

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

The repositories have separate responsibilities and histories. `game` preserves the Android client and its resources; `tools` contains the builder and reverse-engineering utilities; `offline` and `server` implement the two server options; and `builds` owns the APK build/release workflow and downloadable APK archive. Changes are made and reviewed in the repository that owns the code. When a change crosses a repository boundary, update and test the consuming repository's pinned dependency as part of that work.

The APK builder consumes a verified original base APK and a pinned `tools` revision. `tools` in turn pins `offline` as a submodule, so an offline APK is reproducible from recorded source revisions rather than whichever upstream commits happen to be newest. Builds should record the tools revision; update its pin deliberately and verify the resulting variants before publishing.

The planned cross-repository dispatch contract is for `tools`, `offline`, and `server` to notify `builds` when their `main` branch changes. The event is named `upstream-changed` and carries `repo` and `sha` in its payload. `builds` can then build and verify against that exact upstream revision. This is a build/verification signal, not a release: upstream changes do not need to publish a build for every commit, and an event does not publish an APK release.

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
