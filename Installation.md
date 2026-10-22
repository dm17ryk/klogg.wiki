# Installation

Get CILogg from this fork's [GitHub Releases](https://github.com/dm17ryk/klogg/releases). A release can contain several operating systems, CPU architectures, package types, and diagnostic artifacts. Choose an application package, not a symbols/PDB archive.

## Choose the right download

| System | Typical application assets | Choose by |
|---|---|---|
| Windows | `*-x64-Qt6-setup.exe`, `*-arm64-Qt6-setup.exe`, corresponding `*-portable.zip` | Native CPU architecture; installer or extracted portable distribution |
| macOS | `*-mac-x64.dmg`, `*-mac-arm64.dmg` | Intel or Apple Silicon |
| Linux | `*-x86_64.AppImage`, `*-aarch64.AppImage`, distribution-specific `.deb` or `.rpm` | CPU architecture, distribution family, and release label |
| Diagnostics | `*-pdb.zip`, `*-symbols.tar.xz` | Debugging artifacts; not standalone applications |

Asset availability differs between releases. The release page is authoritative. Do not infer a package exists because an earlier release had it, or substitute packages from another fork with the same ancestor.

On 22 October 2026, release `continuous-26.04.2.1043` published Windows x64/ARM64 installers and portable ZIPs, Intel/Apple Silicon DMGs, x86_64/aarch64 AppImages, Ubuntu-labeled DEBs, and Fedora-labeled RPMs. Treat this as an example inventory rather than a promise about future assets.

## Understand the channel

Read the release title, notes, and tag. `continuous-*` releases are testing builds. GitHub's prerelease flag alone does not describe this project's channel accurately. Prefer the release/channel suitable for your workflow and retain the previous working package when evaluating a newer testing build.

Published packages and current source can differ. Record the output of `cilogg --version` in a bug report or automation baseline.

## Verify a download

Download the release's `*-sha256.txt` file. Calculate the hash of the asset you downloaded and compare it with that asset's entry in the checksum file.

Windows PowerShell, with a filename copied from your release:

```powershell
Get-FileHash .\cilogg-26.04.2.1043-x64-Qt6-setup.exe -Algorithm SHA256
```

Linux:

```bash
sha256sum ./CILogg-26.04.2.1043-x86_64.AppImage
```

macOS:

```bash
shasum -a 256 ./cilogg-26.04.2.1043-mac-arm64.dmg
```

These are example filenames from the inspected release. Replace them with the exact downloaded name. A checksum comparison detects mismatched or corrupted bytes; obtain the checksum from the same trusted release.

## Windows

Run the installer for your CPU architecture and follow its installation steps. For a portable ZIP, extract the entire archive into a writable directory and launch the application from that directory. Keep bundled DLLs, plugins, resources, and runtime folders together; copying only `cilogg.exe` is not equivalent to installing the package.

If a shell does not find `cilogg`, run the executable by its full installed/extracted path. PowerShell requires `&` when invoking a quoted executable path:

```powershell
& 'C:\Tools\CILogg\cilogg.exe' --version
& 'C:\Tools\CILogg\cilogg.exe' 'C:\Logs\application.log'
```

The example location is a directory you choose, not an asserted installer destination. A source-build executable additionally needs Qt deployment; see [Building and Contributing](https://github.com/dm17ryk/klogg/wiki/Building-and-Contributing).

## macOS

Choose the DMG matching your processor, open it, and install the application using the package's normal instructions. Keep application bundle contents intact. The `*-update.zip` assets are update payloads; use the DMG when installing manually unless the release explicitly directs otherwise.

Read release notes for the supported macOS version. A package named for an architecture does not establish compatibility with every macOS release on that architecture.

## Linux

For an AppImage, make the downloaded file executable and run it:

```bash
chmod +x ./CILogg-26.04.2.1043-x86_64.AppImage
./CILogg-26.04.2.1043-x86_64.AppImage
```

If it fails with a FUSE-related error, follow the [official AppImage FUSE troubleshooting guide](https://docs.appimage.org/user-guide/troubleshooting/fuse.html). The required package name depends on the distribution and version; do not replace system FUSE packages blindly.

For DEB/RPM downloads, choose the distribution label and architecture actually published for your system and use the distribution's normal local-package installation workflow. A package's presence is not proof it has been tested on every derivative distribution. See release notes and [platform documentation](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/docs/qt-platforms.md).

## Package catalogs and updates

Use the release downloads while CILogg-specific package-manager entries are not verified. This guide does not promise maintained Chocolatey, Scoop, Winget, Homebrew, or distribution-repository entries. Packages for upstream klogg are separate products and versions.

Version-check settings and update behavior are described in [Settings and Performance](https://github.com/dm17ryk/klogg/wiki/Settings-and-Performance). Back up exported configuration and project manifests before moving between builds. Plugins may also depend on an available Python runtime or external tools such as ADB.

Next: [Quick Start](https://github.com/dm17ryk/klogg/wiki/Quick-Start) · [Troubleshooting](https://github.com/dm17ryk/klogg/wiki/Troubleshooting).

Source references: [README installation](https://github.com/dm17ryk/klogg/blob/ca4c6074fea48643810ff6d92182146c427f1b65/README.md#installation), [release inventory](https://github.com/dm17ryk/klogg/releases/tag/continuous-26.04.2.1043).


---

Documentation edition: **22 October 2026** · [Source snapshot](https://github.com/dm17ryk/klogg/tree/ca4c6074fea48643810ff6d92182146c427f1b65) · [Documentation home](https://github.com/dm17ryk/klogg/wiki/Home)
