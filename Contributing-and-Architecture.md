## Understand the layers

OpenAI supplies the signed ChatGPT Linux application. The [upstream community wrapper](https://github.com/ilysenko/codex-desktop-linux) supplies the Linux packaging foundation. Rosterloom adds a configurable ACP Council, Workbench, and optional Linux workflow features on top of that foundation.

- [How Rosterloom works](https://github.com/ashokallu/rosterloom/blob/v0.1.0-preview.1/docs/how-rosterloom-works.md) covers the build, signed inputs, and optional patches.
- [What Rosterloom adds](https://github.com/ashokallu/rosterloom/blob/v0.1.0-preview.1/docs/feature-overview.md) explains features introduced in the fork.
- [Build and packaging](https://github.com/ashokallu/rosterloom/blob/v0.1.0-preview.1/docs/build-and-packaging.md) is the reference for maintainer builds.

## Propose a change

1. Read the repository’s [contribution guide](https://github.com/ashokallu/rosterloom/blob/v0.1.0-preview.1/CONTRIBUTING.md).
2. Keep the change focused and run the relevant checks. Include the source revision, platform, and what you verified in your pull request.
3. For run-time and UI changes, include enough detail to reproduce the behavior and review the result. Maintainers approve CI runs from outside contributors.
4. For security vulnerabilities, use the [private reporting form](https://github.com/ashokallu/rosterloom/security/advisories/new).

The versioned source guides own command details. When behavior changes, update the source guide and its wiki link together.
