<p align="center">
  <img src="media/icon.png" width="128" alt="AudioMirror icon">
</p>

<h1 align="center">AudioMirror</h1>

<p align="center">Play your Windows PC's sound on several headphones at once.<br>
Two people, one laptop, each on their own Bluetooth headphones.</p>

<p align="center">
  <a href="https://apps.microsoft.com/detail/9NRW4MCMD5K9"><img src="https://get.microsoft.com/images/en-us%20dark.svg" width="220" alt="Get AudioMirror from the Microsoft Store"></a><br>
  <sub>Just published. If the Store says "Product not found", try again in a few hours.</sub>
</p>

<p align="center">
  <a href="https://github.com/adnaanaeem/AudioMirror-releases/releases/latest/download/AudioMirrorApp-win-Setup.exe"><b>Download for Windows</b></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/adnaanaeem/AudioMirror-releases/releases/latest/download/AudioMirrorApp-win-Portable.zip">Portable zip</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/adnaanaeem/AudioMirror-releases/releases">All versions</a>
</p>

## Screenshots

_Some screenshots show the next version. **Join party** (listening on phones over Wi-Fi) and the theme choice are in the Microsoft Store version, not in the direct download yet._

<img src="media/party.png" width="700" alt="Main screen with the Join party panel: QR code, address and one phone joined">

| Main screen | Sync two headphones | Sound controls |
|---|---|---|
| <img src="media/dashboard.png" width="260" alt="Main screen: Start button, headphone list and Join party"> | <img src="media/sync.png" width="260" alt="Two headphones ticked with the sync slider"> | <img src="media/sound.png" width="260" alt="Sound tab: master volume and a card for each device"> |

| Presets | App settings and theme | About |
|---|---|---|
| <img src="media/presets.png" width="260" alt="Presets tab"> | <img src="media/app.png" width="260" alt="App tab: Dark, Light or System theme, startup options and connection health"> | <img src="media/about.png" width="260" alt="About screen with developer details"> |

## What it does

- **One button.** Tick your headphones and press Start.
- **One sync slider.** Slide toward the headphone that plays early until they match.
- **Per-device control.** Volume, mute and delay for each output.
- **Presets** such as "Movie night".
- **Recovers by itself** when a Bluetooth headphone drops and comes back.
- **Puts your Windows sound settings back** when you stop or quit.
- **Updates itself** from this page (installed version). Some updates are required: the app will ask you to install them before it can start playing.
- **No driver needed.** A virtual audio cable is supported as an optional extra.

## Install

1. Download and run **AudioMirrorApp-win-Setup.exe**. It installs the .NET 8 Desktop Runtime if your PC does not have it.
2. The installer is not code-signed yet, so Windows may show "Windows protected your PC". Choose **More info**, then **Run anyway**.
3. Pair your headphones in Windows, open AudioMirror, tick them and press **Start**.

Built for Windows 10 (2004 or newer) and Windows 11, 64-bit. Tested on Windows 11.

## Trial and licence

**Microsoft Store:** free for 15 days, then US$12 once (the price may differ by country). The Store handles payment and updates.

**Direct download:**

- **Free for 14 days**, with every feature.
- After that you need a licence key. A key works on **one PC**.
- To get one, open AudioMirror, click **Enter key**, copy your **device code** and send it to the developer on [LinkedIn](https://www.linkedin.com/in/adnaanaeem). Paste the key you receive and press **Activate**.
- Keys are checked on your PC; no account or internet connection is needed to use them.
- After a Windows reinstall or on a new PC you need a new key.

## Good to know

- Bluetooth headphones each add their own delay, which Windows cannot measure reliably, so sync is adjusted by ear.
- AudioMirror can only delay sound, never make it earlier. If sound lags the picture, use your video player's audio-offset setting.
- Without a virtual audio cable, the headphone that is the Windows default plays the original sound directly and cannot be delayed; the others can.
- Using two Bluetooth headphones at once depends on your PC's Bluetooth adapter.
- This is an early version.

## Privacy

AudioMirror collects no personal data. Read the [privacy policy](PRIVACY.md).

## Developer

**Adnan Naeem** · AOMATA TECH · Lahore, Pakistan
[GitHub](https://github.com/adnaanaeem) · [LinkedIn](https://www.linkedin.com/in/adnaanaeem)

This repository holds installers and updates only. The source code is private.
Open-source libraries used are listed, with their licences, in `THIRD_PARTY_LICENSES.txt`.
