| Symptom | Start here |
| --- | --- |
| Signed package verification fails | [Source verification](https://github.com/ashokallu/rosterloom/blob/v0.1.0-preview.1/docs/troubleshooting.md#source-verification-fails). Check the signed metadata and package input before retrying. |
| Rosterloom will not launch | [Launch troubleshooting](https://github.com/ashokallu/rosterloom/blob/v0.1.0-preview.1/docs/troubleshooting.md#the-app-does-not-launch). Check for another running app using the same Codex profile. |
| An ACP agent is unavailable | [ACP diagnosis](https://github.com/ashokallu/rosterloom/blob/v0.1.0-preview.1/docs/agents/acp-troubleshooting.md#diagnosis). Check eligibility, confirm the executable and adapter, complete any required sign-in, and refresh model choices. |
| A retained session will not resume | [Sessions and recovery](https://github.com/ashokallu/rosterloom/blob/v0.1.0-preview.1/docs/agents/acp-troubleshooting.md#sessions-and-recovery). Check the exact session and record the latest error before retrying. |
| You need to reset local state | [Local data and first install](https://github.com/ashokallu/rosterloom/blob/v0.1.0-preview.1/docs/local-data-and-first-install.md). Review the paths before deleting anything that may hold session history or credentials. |

## Reporting a security issue

Use [Report a vulnerability](https://github.com/ashokallu/rosterloom/security/advisories/new) on GitHub to contact maintainers privately. For a normal bug or proposed contribution, see [Contributing and architecture](https://github.com/ashokallu/rosterloom/wiki/Contributing-and-Architecture).

Include the Rosterloom version or commit, affected feature, platform, relevant ACP agent versions, and the smallest useful description of what happened. Remove credentials, session tokens, private paths, and unrelated conversation content from logs and screenshots before sharing them.
