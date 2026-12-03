ACP connects Rosterloom to optional coding agents. A project council records the roles, seats, and guidance for a particular project. To use roles, link a project in Desktop and initialize its council.

## Set up a project

1. Install or update the optional runtimes you want to use. Start with [Supported agents](https://github.com/ashokallu/rosterloom/wiki/Supported-Agents).
2. In **ACP Agents → Help**, open **Set up a project council** and run the shown initialization command from the project root.
3. Run **Detect installed agents** to find installed runtimes. Check eligibility for the agents you want to use.
4. Run **Refresh the model catalog** for enabled agents, then validate the settings and seats against the catalog.
5. In **Council roles**, choose the roles and agents you want for the next task. Review the access settings before sending.

[Copyable commands and explanations for all council files](https://github.com/ashokallu/rosterloom/blob/v0.1.0-preview.1/docs/acp-council.md#commands-at-a-glance)

## What the project files do

| File | What it controls |
| --- | --- |
| `config.jsonc` | Council roles, seat choices, and capacity. |
| `config.jsonc.example` | A reference copy for editing the config. |
| `agents.json` | Project agent enablement. |
| `model-catalog.jsonc` | Discovered models and options. Regenerate it when you change agent runtimes. |
| `local.jsonc` | Optional local overrides. The project ignores it in Git. |
| Role briefs and references | Instructions used for orchestration and individual roles. |
| `ACP-INSTALL.md` | The packaged agent install guide copied into the project. |

Council files describe project preferences. Runtime installation, provider sign-in, and permission grants happen separately. See the [council file reference](https://github.com/ashokallu/rosterloom/blob/v0.1.0-preview.1/docs/acp-council.md#files-in-detail) and [known limitations](https://github.com/ashokallu/rosterloom/blob/v0.1.0-preview.1/docs/acp-council-known-limitations.md).
