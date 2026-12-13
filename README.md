# openbootcamp-mirror

Fallback copies of the third-party files [openbootcamp](https://github.com/jorgechavezxyz/OpenBootCamp) downloads, so its features keep working if an upstream link disappears.

openbootcamp always tries the official source first. It uses this mirror only if that download fails, and it checks every file against the same SHA-256 checksum built into the app. A file changed here is refused exactly as a changed upstream file would be. `SHA256SUMS.txt` lists every file.

The files are attached to the [`pinned` release](../../releases/tag/pinned), unchanged from upstream.

## What's here

| Files | From | Licence |
|---|---|---|
| `kait2en-*-graph.json`, `kait2en-*-XTC-side-48k.wav` | [KaiT2en-Fedora](https://github.com/kaiT2en/KaiT2en-Fedora) at commit `1a4aa1c`, `dsp/profiles/<model>/` (renamed with the profile name) | GPL-3.0-or-later, © André Eikmeyer and the KaiT2en contributors |
| `KaiT2en-Fedora-1a4aa1c-source.tar.gz` | Source of the above, same commit | GPL-3.0-or-later |
| `EqualizerAPO-x64-1.4.2.exe` | [Equalizer APO](https://sourceforge.net/projects/equalizerapo/) 1.4.2 | GPL-2.0, © Jonas Thedering |
| `EqualizerAPO-src-1.4.2.zip` | Equalizer APO 1.4.2 source, from the same release | GPL-2.0 |
| `release_0_2_12.zip` | [PawnIO.Modules](https://github.com/namazso/PawnIO.Modules) 0.2.12 | LGPL-2.1 |
| `PawnIO.Modules-0.2.12-source.tar.gz` | Source of the above | LGPL-2.1 |
| `Drivers-amd64-ReleaseMSSigned.zip` | [mac-precision-touchpad](https://github.com/imbushuo/mac-precision-touchpad) release 2105-3979 | MIT / GPL-2.0 |
| `mac-precision-touchpad-2105-3979-source.tar.gz` | Source of the above | MIT / GPL-2.0 |

## What's not here, and why

- **Apple Boot Camp drivers.** Apple's licence doesn't allow redistribution. openbootcamp finds them in Apple's own software update catalog, the way Brigadier does.
- **Macs Fan Control.** Proprietary freeware with no redistribution licence.
- **PawnIO installer.** Its setup repository states no licence. It will be added here if its author agrees.

If upstream for one of these goes away, openbootcamp can't fetch it, and the feature that needs it reports that clearly.

All credit belongs to the upstream authors. If you maintain one of these projects and want your files removed, open an issue.
