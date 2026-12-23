# Eurofurence VR - VPM listing on GitHub

VRChat Package Manager listing with **UdonMQTT** and **VR Phone World Edition**, plus downloads of the two Windows apps that belong to them. All files come from the GitHub releases of their repos.

**Page:** https://eurofurence-vr.github.io/vpm/
**Listing for VCC:** `https://eurofurence-vr.github.io/vpm/index.json`

| | Repo | How to get it |
|---|---|---|
| UdonMQTT | [UdonMQTT](https://github.com/Eurofurence-VR/UdonMQTT) | Unity package, through VCC |
| VR Phone World Edition | [VR-Phone-World-Edition](https://github.com/Eurofurence-VR/VR-Phone-World-Edition) | Unity package, through VCC |
| OTT UI Builder, ScribanGen | [OTT-UI-Builder](https://github.com/OT-T-Labs/OTT-UI-Builder), [ScribanGen](https://github.com/OT-T-Labs/ScribanGen) | Come with VR Phone World Edition through VCC. The [OT&T Labs listing](https://ot-t-labs.github.io/vpm/) has them too |
| UdonMQTT-Bridge | [UdonMQTT-Bridge](https://github.com/Eurofurence-VR/UdonMQTT-Bridge) | Windows app, installer or ZIP on the page |
| UdonMQTT-VRPhone | [UdonMQTT-VRPhone](https://github.com/Eurofurence-VR/UdonMQTT-VRPhone) | Windows app, installer or ZIP on the page |

## How it works

`source.json` names the repos. `build.py` reads their releases and writes the listing (`index.json`) and the app downloads (`apps.json`); `.github/workflows/listing.yml` runs it every hour and publishes `site/` on GitHub Pages. A new release appears within the hour, or at once with **Actions > Publish listing > Run workflow**.

- **Packages:** every release with a ZIP that has a `package.json` at its root is listed. The version must match the release tag (`v1.2.3`). Drafts and prereleases are left out. Deleting a release removes the version from the listing.
- **Apps:** the newest release, which needs one `.exe` (installer) and one `.zip`.
- When a repo cannot be read or a release is incomplete, the run fails and the published listing stays as it is.

To add a package, put its repo into `packages` in `source.json`.

To build locally: `python build.py`, then serve `site/` with any web server.
