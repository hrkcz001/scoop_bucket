# hrkcz001's Scoop bucket

[![Tests](https://github.com/hrkcz001/scoop_bucket/actions/workflows/ci.yml/badge.svg)](https://github.com/hrkcz001/scoop_bucket/actions/workflows/ci.yml)

Personal [Scoop](https://scoop.sh/) bucket for Windows utilities maintained by
[Andrej Morozov](https://github.com/hrkcz001). Packages are downloaded from their
projects' GitHub releases; this repository contains the installation manifests.

## Packages

| Package | What it does | Links |
| --- | --- | --- |
| `broiler` | DDC/CI brightness and contrast control for external monitors, with a tray interface and CLI. | [Project and usage](https://github.com/hrkcz001/broiler#readme) · [Releases](https://github.com/hrkcz001/broiler/releases) · [Manifest](bucket/broiler.json) |
| `paveconel` | Embedded-controller fan control for HP Pavilion Gaming 15-ec1xxx laptops, with a separate read-only viewer. Hardware-specific; check the project's compatibility and safety notes first. | [Project and usage](https://github.com/hrkcz001/paveconel#readme) · [Releases](https://github.com/hrkcz001/paveconel/releases) · [Manifest](bucket/paveconel.json) |
| `scoopup` | PowerShell module for managing user-defined Scoop package bundles with bounded parallel download prefetch. | [Project and usage](https://github.com/hrkcz001/scoopup#readme) · [Releases](https://github.com/hrkcz001/scoopup/releases) · [Manifest](bucket/scoopup.json) |
| `vitrina` | Managed Vitrina interface for Firefox Developer Edition, with explicit deployment into the browser's Scoop profile. | [Project and usage](https://github.com/hrkcz001/vitrina#readme) · [Releases](https://github.com/hrkcz001/vitrina/releases) · [Manifest](bucket/vitrina.json) |

## Installation

Install [Scoop](https://scoop.sh/) first, then add this bucket from PowerShell:

```powershell
scoop bucket add hrkcz001 https://github.com/hrkcz001/scoop_bucket
```

Install only the packages you want:

```powershell
scoop install hrkcz001/broiler
scoop install hrkcz001/paveconel
scoop install hrkcz001/scoopup
```

Vitrina requires the `versions` bucket for its Firefox Developer Edition dependency:

```powershell
scoop bucket add versions
scoop install hrkcz001/vitrina
# Close Firefox Developer Edition before deploying the interface.
vitrina repair
vitrina status
```

### Package-specific setup

- **Broiler:** Windows startup is opt-in. Enable it in the tray Settings window
  or run `broiler settings set startup.launch_at_login true`. Configuration is
  stored in Scoop's persisted `data` directory; inspect paths with
  `broiler paths --json`. Existing AppData settings require explicit migration.
- **Paveconel:** installation does not enable Windows startup or install, restart
  or reconfigure the cooling service or kernel driver. It includes its own
  WinRing0 driver and does not require NoteBook FanControl. Follow the
  [project documentation](https://github.com/hrkcz001/paveconel#readme) for supported
  hardware and elevated setup. Scoop persists `paveconel.toml`.
- **ScoopUP:** no bundle definitions are included. Define bundles and load the
  module in your PowerShell profile as shown below.
- **Vitrina:** deployment is explicit through `vitrina repair`. It disables Firefox
  and Vitrina self-updates so updates stay under Scoop's control. Close Firefox
  before deployment or uninstall. Removing Vitrina preserves the existing Firefox
  profile and does not remove the Firefox dependency.

Example ScoopUP configuration for `$PROFILE`:

```powershell
$Global:ScoopSets = @{ tools = @('main/git') }
$root = if ($env:SCOOP) { $env:SCOOP } else { Join-Path $HOME 'scoop' }
Import-Module (Join-Path $root 'apps/scoopup/current/ScoopUP.psd1')
Set-Alias sup Invoke-ScoopUP
```

Restart PowerShell after upgrading ScoopUP, or reload it with `Import-Module -Force`.
See each project's README for its complete configuration and usage instructions.

## Updating and removal

Refresh Scoop and bucket manifests, then update the installed packages you use:

```powershell
scoop update
scoop update broiler paveconel scoopup vitrina
```

Only include packages you have installed. After a Vitrina update, close Firefox
and run `vitrina repair` if `vitrina status` reports a pending deployment.

Remove an individual package or stop using the bucket:

```powershell
scoop uninstall broiler
scoop bucket rm hrkcz001
```

A normal uninstall preserves Scoop-managed persisted data. Use `scoop uninstall -p`
only when you also intend to delete that package's persisted data. Removing the
bucket itself does not uninstall its applications. Vitrina's independently owned
Firefox profile remains with the Firefox package even when Vitrina is purged.

## Repository

- [Package manifests](bucket/)
- [Validation workflow](https://github.com/hrkcz001/scoop_bucket/actions/workflows/ci.yml)
- [Report a bucket installation or manifest issue](https://github.com/hrkcz001/scoop_bucket/issues)
- [Scoop manifest documentation](https://github.com/ScoopInstaller/Scoop/wiki/App-Manifests)

Report application bugs in the corresponding project's issue tracker.
The bucket is distributed under the [Unlicense](LICENSE); each application keeps
its own license, declared in its manifest and upstream repository.

README author: [Hermes Agent](https://github.com/NousResearch/hermes-agent).
