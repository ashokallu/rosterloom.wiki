Use the [Ubuntu 24.04 build guide](https://github.com/ashokallu/rosterloom/blob/main/docs/build-ubuntu-24.04.md) for the commands in order. The preview was verified on Ubuntu 24.04 amd64 and ships source archives. You produce the `.deb` locally.

## Choose a build

| Build | When to use it |
| --- | --- |
| First build | Check that your machine can build and launch Rosterloom with optional features disabled. |
| Release profile | Get the ACP Agents panel, Workbench, and the bundled release feature set. Follow the guide’s pinned Rust and helper steps. |

## Build storage and CPU use

Plan for **30 GiB free** for a first build or **50 GiB free** for a fresh
release-profile build. One measured Ubuntu 24.04 amd64 release build with
prebuilt helpers needed **20.9 GiB free** at strict preflight. A cold build
also needs room for Rust output and downloaded dependencies.

Rust compilation and Debian compression use several CPU cores and sustained
disk I/O. The desktop can feel slow during either stage, especially on a
smaller machine or VM. Use disk-backed scratch and check capacity on both
the checkout filesystem and the filesystem containing `TMPDIR`.
[Build storage and CPU use](https://github.com/ashokallu/rosterloom/blob/main/docs/build-ubuntu-24.04.md#build-storage-and-cpu-use)

## Build sequence

1. Check the machine requirements, then clone the repository and select the [preview tag](https://github.com/ashokallu/rosterloom/releases) listed in the build guide.
2. Install the build dependencies and use the guide’s disk-backed work directory.
3. Run the preflight for the profile you chose. The build checks OpenAI’s signed package metadata and the package hash.
4. Build the app, package it using `make deb`, then match the artifact to the guide’s verification steps.
5. Install the verified package using the command in [Verify and install the package](https://github.com/ashokallu/rosterloom/blob/main/docs/build-ubuntu-24.04.md#verify-and-install-the-package).

**Close upstream ChatGPT and any other app using the same Codex profile before opening Rosterloom.** They share that profile by default.

ACP CLIs and provider accounts are optional. Install them after the app launches, using [Supported agents](https://github.com/ashokallu/rosterloom/wiki/Supported-Agents). For advanced build variables and package layouts, see the [build and packaging reference](https://github.com/ashokallu/rosterloom/blob/main/docs/build-and-packaging.md).

## Uninstall and remove local data

Quit Rosterloom. Use `sudo apt remove rosterloom` to remove the package and
keep local data for reinstall. Use `sudo apt purge rosterloom` to also remove
package-managed configuration. Both commands leave your home-directory
data in place.

For a clean uninstall, follow the guide to find and remove Rosterloom's
launcher and updater folders. Back up tasks, ACP worktrees, and rollback
packages first. Keep shared Codex and ChatGPT profiles if you use those
apps. [Uninstall and local data](https://github.com/ashokallu/rosterloom/blob/main/docs/uninstall.md)
