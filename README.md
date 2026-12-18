# Zeepit

**Use any AI. Leak nothing.**

Zeepit runs on your laptop and masks passwords, API keys, tokens, card numbers and personal data before they reach ChatGPT, Claude, Gemini, Copilot, DeepSeek, Mistral and Perplexity, in the browser and in coding tools that use their APIs. The AI sees placeholders such as `[EMAIL_1]` instead. In coding tools and API calls the answers come back with the real values put back, so your work flows as usual. The real values never leave your machine.

## Download

| Platform | Installer |
|---|---|
| macOS (Apple silicon and Intel) | [zeepit-macos.dmg](https://github.com/zeepit/zeepit-releases/releases/latest/download/zeepit-macos.dmg) |
| Windows 10 and 11 | [zeepit-windows-setup.exe](https://github.com/zeepit/zeepit-releases/releases/latest/download/zeepit-windows-setup.exe) |

The macOS app is signed with an Apple Developer ID and notarized by Apple. The Windows installer is not signed yet, so SmartScreen may show a warning: choose **More info**, then **Run anyway**.

## Updates

Zeepit updates itself. When a new version is out, the app shows **Restart to update**; every update is signed and checked before it installs. You can also choose **Check for updates…** from the menu bar icon.

## Verify a download

Each release lists `SHA256SUMS`. On macOS:

```
shasum -a 256 zeepit-macos.dmg
```

On Windows (PowerShell):

```
Get-FileHash zeepit-windows-setup.exe -Algorithm SHA256
```

The result must match the line for that file in `SHA256SUMS`.

## Teams

Admins manage seats, policy and devices in the console at [zeepit.com](https://zeepit.com). Members install Zeepit and join with the invite link from their admin.

## Coming from aig

Zeepit was previously called aig. Install Zeepit once by hand: on first launch it moves your settings and certificate over and removes the old app. From then on it updates itself.

## Contact

[hello@zeepit.com](mailto:hello@zeepit.com)

This repository holds release files only.
