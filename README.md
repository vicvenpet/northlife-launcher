# Northlife Launcher Releases

**Official releases and updates for the Northlife Minecraft Launcher.**

This repository hosts the official compiled releases of Northlife Launcher.

It is used by the launcher's automatic update system to check for new versions, download updates and distribute new builds to the Northlife community.

---

## Purpose

Unlike the source code repository, this repository is dedicated to distributing ready-to-install launcher builds.

It provides:

- Official launcher releases.
- Versioned application builds.
- Windows installers.
- Portable application builds.
- Automatic update distribution.
- Release notes and version history.

---

## Automatic Updates

Northlife Launcher uses `electron-updater` to manage application updates through GitHub Releases.

The update process works as follows:

1. The launcher checks GitHub for a newer release.
2. If an update is available, the launcher retrieves the release information.
3. The update is downloaded in the background.
4. The application notifies the user when the update is ready.
5. The user can install the update and restart the launcher.

Updates are distributed independently of the source code repository.

---

## Release Assets

Each release may contain:

| Asset | Description |
|---|---|
| `.exe` | Windows installer |
| `.exe` (portable) | Portable launcher build |
| `.blockmap` | Update differential download metadata |
| `latest.yml` | Update manifest used by electron-updater |

The exact assets depend on the build configuration.

---

## Publishing a Release

Releases are generated using the Northlife Launcher source project.

### Requirements

- Node.js
- npm
- GitHub account
- GitHub Personal Access Token with repository Contents read/write permissions

### Configure GitHub Token

In PowerShell:

```powershell
$env:GH_TOKEN="YOUR_GITHUB_TOKEN"
```

### Publish

From the source code repository:

1. Update the application version in `package.json`.
2. Make sure the application builds successfully.
3. Publish the release using:

```bash
npm run release
```

The configured electron-builder publishing process uploads the generated release assets to this repository.

---

## Versioning

Northlife Launcher follows semantic versioning:

`MAJOR.MINOR.PATCH`

Examples:

- `1.0.0` — Initial stable release.
- `1.1.0` — New features.
- `1.1.1` — Bug fixes.

Each release should include relevant changes and installation information.

---

## Related Projects

| Repository | Purpose |
|---|---|
| [northlife-source](https://github.com/vicvenpet/northlife-source) | Launcher source code |
| [northlife](https://github.com/vicvenpet/northlife) | Minecraft mods and server content |
| [northlife-launcher](https://github.com/vicvenpet/northlife-launcher) | Compiled releases and automatic updates |

---

## Important

- Do not upload source code to this repository.
- Do not manually modify generated update manifests.
- Do not remove release assets required by existing launcher installations.
- Never publish private GitHub tokens or credentials.
- Keep release versions consistent with the source project's `package.json`.

---

## Northlife

**Official launcher distribution channel for Northlife Minecraft.**

*One community. One launcher. Always up to date.*
