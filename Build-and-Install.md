Use the [Ubuntu 24.04 build guide](https://github.com/ashokallu/rosterloom/blob/v0.1.0-preview.1/docs/build-ubuntu-24.04.md) for the commands in order. The preview was verified on Ubuntu 24.04 amd64 and ships source archives. You produce the `.deb` locally.

## Choose a build

| Build | When to use it |
| --- | --- |
| First build | Check that your machine can build and launch Rosterloom with optional features disabled. |
| Release profile | Get the ACP Agents panel, Workbench, and the bundled release feature set. Follow the guide’s pinned Rust and helper steps. |

## Build sequence

1. Check the machine requirements, then clone the repository and select the [preview tag](https://github.com/ashokallu/rosterloom/releases/tag/v0.1.0-preview.1).
2. Install the build dependencies and use the guide’s disk-backed work directory.
3. Run the preflight for the profile you chose. The build checks OpenAI’s signed package metadata and the package hash.
4. Build the app, package it using `make deb`, then match the artifact to the guide’s verification steps.
5. Install the verified package using the command in [Verify and install the package](https://github.com/ashokallu/rosterloom/blob/v0.1.0-preview.1/docs/build-ubuntu-24.04.md#verify-and-install-the-package).

**Close upstream ChatGPT and any other app using the same Codex profile before opening Rosterloom.** They share that profile by default.

ACP CLIs and provider accounts are optional. Install them after the app launches, using [Supported agents](https://github.com/ashokallu/rosterloom/wiki/Supported-Agents). For advanced build variables and package layouts, see the [build and packaging reference](https://github.com/ashokallu/rosterloom/blob/v0.1.0-preview.1/docs/build-and-packaging.md).
