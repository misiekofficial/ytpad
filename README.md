<div align="center">
 
<img src="docs/icon.png" width="96" alt="YTPad icon">
 
# YTPad
 
**A free soundboard for Discord and games – paste a YouTube link, press a hotkey, everyone hears it.**
 
[![Latest release](https://img.shields.io/github/v/release/misiekofficial/ytpad?label=download&color=2f8f4e)](https://github.com/misiekofficial/ytpad/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/misiekofficial/ytpad/total?color=1f6aa5)](https://github.com/misiekofficial/ytpad/releases)
![Windows](https://img.shields.io/badge/Windows-10%20%7C%2011-0078D6)
 
[**⬇ Download YTPad**](https://github.com/misiekofficial/ytpad/releases/latest) · [Setup with Discord](#-setup-with-discord) · [FAQ](#-faq) · [Po polsku](#-po-polsku)
 
<img src="docs/screenshot.png" alt="YTPad main window" width="820">
 
</div>
 
---
 
## ✨ Features
 
- **YouTube links → sounds.** Paste a link, optionally pick a fragment (`From 1:23` – `To 1:30`) and it's on your board. `?t=90` links set the start automatically.
- **Local files too.** MP3, WAV, OGG, FLAC, M4A, OPUS, MP4…
- **Global hotkeys.** Every sound can have its own shortcut that works inside games, plus one "Stop all" hotkey.
- **Tiles, categories and search.** Colourful tiles, your own categories (Memes, Music, …), instant search by name or hotkey.
- **You stay audible.** Your real microphone is mixed in, so friends hear you *and* the sounds.
- **Hear it yourself.** Sounds also play in your headphones, with separate volume sliders.
- **Even loudness.** Clips are normalized, so quiet and loud ones sound the same.
- **Lives in the tray.** Closing the window hides YTPad next to the clock and hotkeys keep working. It can also start with Windows.
- **Polish and English.** Picked automatically from your Windows language, or changed in ⚙ Settings.
- **Updates itself.** A green bar shows up when there is a new version. One click and it's done, and your sounds stay.
 
## ⬇ Download & install
 
1. Download **`YTPad-Setup-x.y.exe`** from the [latest release](https://github.com/misiekofficial/ytpad/releases/latest).
2. Run it and click through the installer. **No admin rights needed**, and everything is included (no Python or other installs).
3. Start YTPad from the Start menu or desktop.
 
> **"Windows protected your PC"?** The installer isn't code-signed (certificates are expensive), so SmartScreen warns about it. Click **More info → Run anyway**.
 
## 🎧 Setup with Discord
 
YTPad sends sounds into a virtual microphone, so you need the free **[VB-Audio Virtual Cable](https://vb-audio.com/Cable/)** (YTPad shows a button to get it if it's missing).
 
1. Install VB-Cable and restart your PC.
2. In YTPad open **⚙ Settings → Audio**:
   - **Virtual cable (Discord):** `CABLE Input`
   - **Monitor (headphones):** your headphones
   - **Your microphone:** your real mic, and keep *"Pass your microphone into the cable"* ticked
 
   <img src="docs/settings.png" alt="YTPad audio settings" width="520">
 
3. In Discord open **User Settings → Voice & Video**:
   - **Input device:** `CABLE Output (VB-Audio Virtual Cable)`
   - Turn **off** Noise Suppression and Echo Cancellation, or Discord will cut the sounds.
 
The same works for games, OBS, Zoom or any other app that lets you choose a microphone.
 
## 💡 Tips
 
| Action | How |
|---|---|
| Edit a sound (hotkey, volume, category, colour, name, delete) | **Right-click** its tile |
| Rename or delete a category | **Right-click** the category |
| Search | `Ctrl+F` |
| Stop everything | `Ctrl+Shift+X` (changeable) or the **■ Stop** button |
| Quit completely | Tray icon → **Quit** |
 
## 🔄 Updates
 
YTPad checks this repository's latest release on startup and every 6 hours. Updates are small (~60 KB) and install in place, keeping your sounds and settings. yt-dlp updates itself daily, so YouTube downloads keep working when YouTube changes something.
 
Every update is **digitally signed (Ed25519)**. YTPad refuses any package that isn't signed by the project's key, so a tampered or fake update can't be installed.
 
## ❓ FAQ
 
**Discord doesn't hear the sounds.** Check that Discord's input is `CABLE Output` and YTPad's virtual cable is `CABLE Input`, and turn off Discord's noise suppression.
 
**Hotkeys don't work in one game.** That game probably runs as administrator. Run YTPad as administrator too.
 
**"HTTP Error 403" when downloading.** YouTube changed something. Restart YTPad so it can update yt-dlp, then try again.
 
**Where are my sounds stored?** In `%APPDATA%\YTPad`. You can also use ⚙ Settings → About → *Open sounds folder*. Uninstalling asks whether to keep them.
 
## 🛠 Built with
 
[Python 3.12](https://www.python.org/) · [CustomTkinter](https://github.com/TomSchimansky/CustomTkinter) · [yt-dlp](https://github.com/yt-dlp/yt-dlp) + [Deno](https://deno.com/) · [FFmpeg](https://ffmpeg.org/) · [sounddevice / PortAudio](https://python-sounddevice.readthedocs.io/) · [keyboard](https://github.com/boppreh/keyboard) · [pystray](https://github.com/moses-palmer/pystray) · [NSIS](https://nsis.sourceforge.io/) installer
 
## 🇵🇱 Po polsku
 
**YTPad** to darmowy soundboard w stylu Soundpada. Wklejasz link z YouTube, wycinasz fragment, przypisujesz skrót klawiszowy, a znajomi na Discordzie albo w grze słyszą dźwięk razem z Tobą.
 
- **[Pobierz instalator](https://github.com/misiekofficial/ytpad/releases/latest)**, uruchom go i klikaj „Dalej”. Nie potrzeba uprawnień administratora.
- Zainstaluj darmowy **[VB-Audio Virtual Cable](https://vb-audio.com/Cable/)**. W YTPad ustaw ⚙ Ustawienia → Audio → kabel: `CABLE Input`, a w Discordzie jako mikrofon wybierz `CABLE Output` i wyłącz redukcję szumów.
- Kliknij prawym przyciskiem na kafelek, żeby ustawić skrót, kolor, kategorię albo nazwę.
- Program sam się aktualizuje, a język (polski/angielski) zmienisz w ustawieniach.
 
---
 
<sub>YTPad is not affiliated with Soundpad, Discord, YouTube or VB-Audio. Only add audio you have the right to use.</sub>
