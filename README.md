# Illustra Desktop downloads

Get the Windows or macOS installer from the [latest release](https://github.com/aminsaifanoa-web/illustra-downloads/releases/latest). This repository contains download instructions and installer releases, not the application source code.

## Windows (64-bit)

1. Download `Illustra-1.0.0.msi` and double-click it.
2. Follow the installer prompts, then open **Illustra** from the Start menu.

If Microsoft Defender SmartScreen warns that the installer is unrecognized, confirm that you downloaded it from the official release above and that its checksum matches. If you trust the download and Windows offers the option, select **More info** → **Run anyway**.

## macOS (Apple silicon)

1. Download and open `Illustra-1.0.0.dmg`.
2. Drag **Illustra.app** into **Applications**, then eject the disk image.
3. Open **Illustra** from **Applications**.

If Gatekeeper says it cannot verify the developer, confirm the download and checksum first. On supported macOS versions, Control-click **Illustra** and select **Open**. If that option does not work, try opening the app once, then go to **System Settings** → **Privacy & Security** → **Open Anyway** and confirm.

## SHA-256 checksums

| Installer | SHA-256 |
| --- | --- |
| `Illustra-1.0.0.msi` | `b60cb1a179326bcb6156f348c58913657552a9ac30db562d31928144244b4544` |
| `Illustra-1.0.0.dmg` | `ee426a3f65782b5b0ec8950444bd209e7ab0389d0a2030354d6e6c7896aba947` |

From the download folder, run `Get-FileHash .\Illustra-1.0.0.msi -Algorithm SHA256` in PowerShell or `shasum -a 256 Illustra-1.0.0.dmg` in macOS Terminal.
