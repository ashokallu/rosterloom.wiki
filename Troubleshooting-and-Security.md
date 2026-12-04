| Symptom | Start here |
| --- | --- |
| Signed package verification fails | [Source verification](https://github.com/ashokallu/rosterloom/blob/main/docs/troubleshooting.md#source-verification-fails). Check the signed metadata and package input before retrying. |
| Rosterloom will not launch | [Launch troubleshooting](https://github.com/ashokallu/rosterloom/blob/main/docs/troubleshooting.md#the-app-does-not-launch). Check for another running app using the same Codex profile. |
| An ACP agent is unavailable | [ACP diagnosis](https://github.com/ashokallu/rosterloom/blob/main/docs/agents/acp-troubleshooting.md#diagnosis). Check eligibility, confirm the executable and adapter, complete any required sign-in, and refresh model choices. |
| A retained session will not resume | [Sessions and recovery](https://github.com/ashokallu/rosterloom/blob/main/docs/agents/acp-troubleshooting.md#sessions-and-recovery). Check the exact session and record the latest error before retrying. |
| You want to uninstall or reset local state | [Uninstall and local data](https://github.com/ashokallu/rosterloom/blob/main/docs/uninstall.md) explains which folders are Rosterloom-specific and which ones other apps share. Back up any history, credentials or working copies you need before deleting files. |

## Reporting a security issue

Use [Report a vulnerability](https://github.com/ashokallu/rosterloom/security/advisories/new) on GitHub to contact maintainers privately. For a normal bug or proposed contribution, see [Contributing and architecture](https://github.com/ashokallu/rosterloom/wiki/Contributing-and-Architecture).

Include the Rosterloom version or commit, affected feature, platform, relevant ACP agent versions, and the smallest useful description of what happened. Remove credentials, session tokens, private paths, and unrelated conversation content from logs and screenshots before sharing them.
