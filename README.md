# Scale TubeHero downloads

Scale TubeHero is a desktop app for macOS, Windows and Linux. You bring a topic, your own AI agent plans, writes and builds a long video for your channel, and you approve the script and the storyboard with its cost. It is for Pro and Pro Max members of ScalePlus. Learn more at [scale.gg/scale-tubehero](https://scale.gg/scale-tubehero/).

This repository holds the installers only. The links always get the newest version:

| Computer | File |
|---|---|
| Mac (Apple silicon and Intel) | [Scale-TubeHero-mac.dmg](https://github.com/MonarchLabsLLC/Scale-TubeHero/releases/latest/download/Scale-TubeHero-mac.dmg) |
| Windows 10 or 11 (64-bit) | [Scale-TubeHero-Setup.exe](https://github.com/MonarchLabsLLC/Scale-TubeHero/releases/latest/download/Scale-TubeHero-Setup.exe) |
| Linux (64-bit) | [Scale-TubeHero-linux.AppImage](https://github.com/MonarchLabsLLC/Scale-TubeHero/releases/latest/download/Scale-TubeHero-linux.AppImage) |

After you install it, the app's Setup page checks your computer and installs anything else it needs. Need help? Go to [support.scale.gg](https://support.scale.gg/).

### First open: the installers are not code-signed yet

macOS and Windows show a warning the first time you open the app, because the files are not signed by an identified developer yet.

**macOS.** Open the `.dmg` and drag **Scale TubeHero** to **Applications**. The first time you open it, macOS says *"Scale TubeHero" Not Opened: Apple could not verify "Scale TubeHero" is free of malware* (older macOS versions say it *cannot be opened because the developer cannot be verified*). To open it:

1. Click **Done** (not **Move to Trash**).
2. Open **System Settings → Privacy & Security**.
3. Scroll down to the message about Scale TubeHero and click **Open Anyway**.
4. Enter your Mac password, then click **Open Anyway** again.

You do this only once. On macOS 14 or older you can also Control-click the app in Applications, choose **Open**, then click **Open**. If macOS ever says the app *is damaged*, run `xattr -dr com.apple.quarantine "/Applications/Scale TubeHero.app"` in Terminal, then open it again.

**Windows.** When you run `Scale-TubeHero-Setup.exe`, a blue window says *Windows protected your PC* (Microsoft Defender SmartScreen) and only shows **Don't run**. Click **More info**, check that the app is `Scale-TubeHero-Setup.exe`, then click **Run anyway**. The installer sets the app up for your user account; you do not need to be an administrator. Your browser can also say the file *isn't commonly downloaded*: choose **Keep** (in Edge: **⋯ → Keep → Show more → Keep anyway**).

**Linux.** Make the file executable, then run it: `chmod +x Scale-TubeHero-linux.AppImage && ./Scale-TubeHero-linux.AppImage`. Ubuntu 22.04 and newer also need `sudo apt install libfuse2` once.

**Updates.** After the first open, you do not need to download anything again. The app downloads each new version by itself and the sidebar shows **Restart to finish**. On a Mac, keep the app in your **Applications** folder: a copy opened straight from the `.dmg` cannot replace itself, and the sidebar says so.

## Copyright

Copyright (c) 2026 Monarch Labs, LLC (Scale and Scale.gg). All rights reserved. The installers include fonts under the SIL Open Font License 1.1 and other open-source parts under their own licenses; their license files are included with the app.

Scale TubeHero is not made by, approved by or connected with YouTube or Google.
