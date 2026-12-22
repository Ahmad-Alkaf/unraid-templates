# Unraid templates for KafLabs apps

This repository holds the Docker templates of [KafLabs](https://kaflabs.com) apps for
[Unraid](https://unraid.net) Community Applications (the Apps tab of an Unraid server).

| App | Template | Image | Support |
|---|---|---|---|
| [PDF Anvil](https://github.com/Ahmad-Alkaf/pdf-anvil): PDF tools that run in your browser | [`templates/pdf-anvil.xml`](templates/pdf-anvil.xml) | `ghcr.io/ahmad-alkaf/pdf-anvil` | [GitHub issues](https://github.com/Ahmad-Alkaf/pdf-anvil/issues) |

## Install

1. In the Unraid web interface, open the **Apps** tab.
2. Search for **PDF Anvil**, and click **Install**.
3. Keep the default host port (8074) or set a free port, and click **Apply**.
4. Open the web interface from the container icon on the **Docker** tab (**WebUI**).

The container needs no volume and no environment variable.

## Files

- `templates/`: one Docker template (XML) for each app.
- `ca_profile.xml`: the repository profile for Community Applications.
- `icons/`: the icons that the templates and the profile use.

To report a problem with an app, open an issue in the repository of that app. To report a problem with
a template, open an issue in this repository.

## License

The files in this repository are licensed under the GNU Affero General Public License v3.0 only
(AGPL-3.0-only). See [LICENSE](LICENSE).
