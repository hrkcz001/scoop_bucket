<img src="docs/images/icon.svg" alt="hrkcz001's Scoop bucket icon" width="64" height="64">

# hrkcz001's Scoop bucket

[![Tests](https://img.shields.io/github/actions/workflow/status/hrkcz001/scoop_bucket/ci.yml?branch=master&label=Tests&style=flat-square)](https://github.com/hrkcz001/scoop_bucket/actions/workflows/ci.yml) [![License: Unlicense](https://img.shields.io/badge/license-Unlicense-555555?style=flat-square)](LICENSE)

Windows application manifests maintained by [hrkcz001](https://github.com/hrkcz001). Packages come from the projects' GitHub releases.

## Installation

Install [Scoop](https://scoop.sh/), then add the bucket from PowerShell:

```powershell
scoop bucket add hrkcz001 https://github.com/hrkcz001/scoop_bucket
scoop install hrkcz001/broiler
```

## Packages

| Package | Purpose | Scoop version | Downloads |
| --- | --- | --- | --- |
| [Broiler](https://github.com/hrkcz001/broiler) | DDC/CI monitor profiles, tray and CLI. | [![Scoop version](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2Fhrkcz001%2Fscoop_bucket%2Fmaster%2Fbucket%2Fbroiler.json&query=%24.version&label=Scoop&color=b6a16b&style=flat-square)](https://github.com/hrkcz001/scoop_bucket/blob/master/bucket/broiler.json) | [Releases](https://github.com/hrkcz001/broiler/releases) |
| [Paveconel](https://github.com/hrkcz001/paveconel) | HP Pavilion Gaming EC fan control and telemetry. In development; hardware-specific. | [![Scoop version](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2Fhrkcz001%2Fscoop_bucket%2Fmaster%2Fbucket%2Fpaveconel.json&query=%24.version&label=Scoop&color=b6a16b&style=flat-square)](https://github.com/hrkcz001/scoop_bucket/blob/master/bucket/paveconel.json) | [Releases](https://github.com/hrkcz001/paveconel/releases) |
| [ScoopUP](https://github.com/hrkcz001/scoopup) | User-defined Scoop bundles with parallel download prefetch. | [![Scoop version](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2Fhrkcz001%2Fscoop_bucket%2Fmaster%2Fbucket%2Fscoopup.json&query=%24.version&label=Scoop&color=b6a16b&style=flat-square)](https://github.com/hrkcz001/scoop_bucket/blob/master/bucket/scoopup.json) | [Releases](https://github.com/hrkcz001/scoopup/releases) |
| [Vitrina](https://github.com/hrkcz001/vitrina) | Managed Firefox Developer Edition interface. In development. | [![Scoop version](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2Fhrkcz001%2Fscoop_bucket%2Fmaster%2Fbucket%2Fvitrina.json&query=%24.version&label=Scoop&color=b6a16b&style=flat-square)](https://github.com/hrkcz001/scoop_bucket/blob/master/bucket/vitrina.json) | [Releases](https://github.com/hrkcz001/vitrina/releases) |

Click a version badge to inspect its manifest. Install any package with `scoop install hrkcz001/<package>`.

## Usage

```powershell
scoop update
scoop update broiler
scoop uninstall broiler
scoop bucket rm hrkcz001
```

Replace `broiler` with the installed package you want to manage. Removing the bucket does not uninstall its apps. Ordinary uninstall retains Scoop-persisted data; `-p` explicitly deletes it.

## Notes

- Broiler needs DDC/CI enabled on an external monitor. Startup and AppData migration are opt-in.
- Paveconel installation does not configure or restart the cooling service or driver. Read its hardware and safety notes before setup. Never delete a package directory still backing a registered service or loaded driver.
- ScoopUP needs bundle definitions and a module import in your PowerShell profile. Installation does not edit the profile.
- Vitrina needs `scoop bucket add versions`. Close Firefox, then run `vitrina repair` before first launch. Deployment disables Firefox and Vitrina self-updates; update with Scoop. Removing Vitrina preserves the Firefox profile and dependency.

Each project's README covers configuration. Report app bugs in its own issue tracker and manifest problems [here](https://github.com/hrkcz001/scoop_bucket/issues).

## License

[Unlicense](LICENSE) for the bucket. Applications keep the licenses declared in their manifests.

Documentation edited with help from [Hermes Agent](https://github.com/NousResearch/hermes-agent).
