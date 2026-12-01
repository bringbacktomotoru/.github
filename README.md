# The Tomotoru Revival Project

We preserve and revive the Android edition of **Tomotoru** (*Hello Kitty Happy Life*). The project maintains the original client, tools, and server components, and builds playable Android editions.

## Repositories

| Repository | Purpose |
| --- | --- |
| [bringbacktomotoru.github.io](https://github.com/bringbacktomotoru/bringbacktomotoru.github.io) | Project website and information. |
| [builds](https://github.com/bringbacktomotoru/builds) | APK archive, CI builds, and versioned Android releases. |
| [game](https://github.com/bringbacktomotoru/game) | Preserved Android client sources, resources, and metadata. |
| [offline](https://github.com/bringbacktomotoru/offline) | Java server embedded in offline APKs. |
| [server](https://github.com/bringbacktomotoru/server) | JavaScript backend for online APKs. |
| [tools](https://github.com/bringbacktomotoru/tools) | APK and asset tooling, integration tests, and build orchestration. |

## Build flow

The `tools` and `offline` projects provide the inputs for APK builds in `builds`; the online edition connects to the separately operated `server`. CI validates changes and builds artifacts. Tested APK releases are published from version tags in `builds`. See the [build documentation](https://github.com/bringbacktomotoru/builds#readme) for details, and the [project profile](profile/README.md) for more about the editions.

## Contributing and security

See [CONTRIBUTING.md](CONTRIBUTING.md) for contribution guidance and [SECURITY.md](SECURITY.md) to report a vulnerability privately.
