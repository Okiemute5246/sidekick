# Sidekick

Turn an Android phone or tablet into a control panel for your Windows laptop. See what's slowing it down, close apps, open your favourites, and ask Claude for help.

### [⬇ Download Sidekick.zip](https://github.com/Okiemute5246/sidekick/releases/latest/download/Sidekick.zip)

![Sidekick on a tablet](screenshots/tablet-home.png)

## What it does

- Shows processor, memory, disk and network use, and the apps using the most
- Shows battery level and time left, and SSD temperature where the laptop reports it
- Closes apps, and opens the ones you choose
- Lets you ask Claude to check or change things. You approve anything that closes an app or runs a command
- Works by USB cable or over Wi-Fi

## You need

- A laptop with 64-bit Windows 11, or Windows 10 from 2018 or newer
- A phone or tablet with Android 11 or newer
- A USB cable that carries data, not only power
- An internet connection for the setup

## Set it up

1. **Turn on USB debugging on the phone or tablet.** In Settings > About, tap *Build number* seven times. Then open Developer options and turn on *USB debugging*.
2. **Download [Sidekick.zip](https://github.com/Okiemute5246/sidekick/releases/latest/download/Sidekick.zip)** and unzip the whole folder: right-click it and choose *Extract All*.
3. **Plug in the phone or tablet**, unlock it, and open **Setup** in the unzipped folder.
4. When the device asks to allow USB debugging, tap **Allow**.

Windows may say it doesn't recognise Setup, because it isn't signed by a registered publisher. Choose *More info > Run anyway* only if you're happy to trust it.

Setup downloads Python (python.org), psutil (pypi.org) and Android Platform-Tools (google.com). It doesn't need administrator rights. The full guide, with help for problems, is *Read me first* inside the zip.

**Ask Claude is optional.** It uses your own Claude account through [Claude Code](https://claude.com/claude-code). Everything else works without it.

## Before you start

Whoever holds the phone or tablet can close apps on your laptop and approve commands from Claude. Only connect your own device, keep its screen lock on, and use the Wi-Fi option only on networks you trust.

If you lose the device, press Windows + R, enter `%LOCALAPPDATA%\Sidekick`, and open **Lock out devices**. To remove Sidekick, open **Uninstall** in the same folder.

## Optional: mute a tablet's power-off and startup sounds

Some tablets play a sound when they turn off and on. Sidekick can mute them. This has only been tested on one tablet, and it's off unless you turn it on. With the cable plugged in, open PowerShell and run:

```powershell
& "$env:LOCALAPPDATA\Sidekick\platform-tools\adb.exe" shell am broadcast -n local.laptop.dashboard/.Link --ez quiet true
```

Use `false` instead of `true` to turn it off.

## Screenshots

These use sample data.

| App details | Light mode | Ask Claude |
|---|---|---|
| ![App details](screenshots/tablet-app-details.png) | ![Light mode](screenshots/tablet-light.png) | ![Ask Claude](screenshots/tablet-ask-claude.png) |

| Phone: speed | Phone: shortcuts | Phone: Ask Claude |
|---|---|---|
| ![Speed](screenshots/phone-speed.png) | ![Shortcuts](screenshots/phone-shortcuts.png) | ![Ask Claude](screenshots/phone-ask-claude.png) |

## Licence

Sidekick, including everything of its own in Sidekick.zip, is free to use, change and share under the [MIT licence](LICENSE). Python, psutil and Android Platform-Tools, which Setup downloads, have their own licences.

Sidekick is an independent project. It isn't made or endorsed by Anthropic, Google or Microsoft.
