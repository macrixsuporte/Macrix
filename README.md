# Macrix

**English** · [Português](README.pt-BR.md)

Keyboard and mouse macros for Windows, no code required. Macrix waits for the right image to show up on screen, then presses your keys and clicks for you.

**[Download the latest version](https://github.com/macrixsuporte/Macrix/releases/latest)** (get the `Macrix-Setup` file) · Windows 10 and 11 · free, no sign-up · [Website](https://macrixsuporte.github.io/Macrix/)

![Macrix main window with an action list in mixed mode](images/04.webp)

## What it does

- **Acts when the image appears:** crop a button from your screen and Macrix only acts once it shows up.
- **Sequential, parallel or mixed:** run actions one after another, several at once, or both in the same profile.
- **Full control over timing:** delay, key hold time, repeats and intervals.
- **Only in the window you pick:** the macro pauses by itself when you switch windows.
- **Profiles and global hotkeys:** start, stop or restart a macro from any window.
- **Sound or spoken alerts:** offline, with the match highlighted on screen.
- **Explains what happened:** a diagnosis tells you why an action did or didn't fire.
- **Nine languages:** English, Portuguese (Brazil), Spanish, German, Italian, Russian, Turkish, Chinese (Simplified) and Japanese.

## Your first macro in three steps

1. **Build the list.** Click **New action**, type the key or record what you do, and give it a name.
2. **Set when to act.** Pick a reference image from your screen, the delay and how many times to repeat.
3. **Press the hotkey.** Press it again to stop whenever you want.

## Screens

| Wait for an image | Edit the image |
|---|---|
| ![Action editor: wait for an image on screen before acting](images/06.webp) | ![Image editor with background removal, eraser brush and zoom](images/10.webp) |
| **Set the timing** | **Follow it live** |
| ![Action editor: delay, hold time and repeats](images/07.webp) | ![Output panel: what each action did while the macro runs](images/13.webp) |

## Windows flagged the installer?

Programs that simulate the keyboard and mouse are often flagged by mistake. Download Macrix only from this page, check the file as shown below, and then follow the [step-by-step guide with pictures](https://macrixsuporte.github.io/Macrix/#guide).

## Check your download

Every release includes a `SHA256SUMS.txt` file. In PowerShell, inside the download folder:

```powershell
Get-FileHash .\Macrix-Setup-*.exe
```

The result must match the line for that file. Macrix's built-in updater refuses any file that doesn't match.

## Good to know

- Installs for your Windows user only, with no admin prompt. Your macros stay on your PC.
- The only connection Macrix makes on its own is checking for updates, and you can turn that off.
- Use Macrix only where automation is allowed. Many games and services prohibit this kind of tool, and you are responsible for how you use it.
- This repository only hosts the website and the official installers. The source code is not public.

Support: macrix.suporte@gmail.com
