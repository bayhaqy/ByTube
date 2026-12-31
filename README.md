English | [Bahasa Indonesia](README.id.md)

<p align="center"><img src="docs/icon.png" width="112" alt="ByTube"></p>
<h1 align="center">ByTube</h1>
<p align="center">A kid-friendly video app for Android TV, phones and tablets.<br>Children only see the channels and playlists a parent has approved.</p>
<p align="center">
  <a href="https://github.com/bayhaqy/ByTube/releases/download/v3.4/ByTube-v3.4.apk"><img src="https://img.shields.io/badge/Download_APK-ByTube_v3.4-2ea44f?style=for-the-badge&logo=android&logoColor=white" alt="Download APK" height="42"></a>
</p>
<p align="center">
  <img src="https://img.shields.io/badge/Android-5.0%2B-3ddc84" alt="Android 5.0+">
  <img src="https://img.shields.io/badge/TV%20%7C%20Phone%20%7C%20Tablet-supported-4a36c9" alt="TV, phone, tablet">
  <img src="https://img.shields.io/badge/languages-24-00a8a8" alt="24 languages">
  <a href="CHANGELOG.md"><img src="https://img.shields.io/badge/changelog-v3.4-blue" alt="Changelog"></a>
</p>

## Contents
[Why ByTube](#why-bytube) · [Features](#features) · [Screenshots](#screenshots) · [Install](#install) · [Requirements](#requirements-and-limits) · [Disclaimer](#disclaimer)

## Why ByTube
My six-year-old likes watching videos on TV, but open video apps can lead anywhere: unsuitable content, ads, and no natural stopping point. ByTube puts the parent in charge of what can be watched and for how long.

## Features
| For children | For parents |
|---|---|
| Familiar layout: home, search, channels, playlists, history | PIN-protected Parent mode |
| Only approved channels, including search and recommendations | Add or remove channels and playlists from the TV |
| 13 painted themes, 26 colours and a tappable mascot | Daily time limit, optional TV-off when time is up |
| Remote, touch and keyboard friendly | 24 languages, video quality, subtitles |
| Subtitles, including auto-translate when the video offers it | Regular YouTube still available behind the PIN |

## Screenshots

### Watching
<table>
<tr>
<td width="50%" align="center"><a href="docs/screenshots/01-home.jpg"><img src="docs/screenshots/01-home.jpg" alt="Home"></a><br><sub>Home</sub></td>
<td width="50%" align="center"><a href="docs/screenshots/02-search.jpg"><img src="docs/screenshots/02-search.jpg" alt="Search inside approved channels"></a><br><sub>Search inside approved channels</sub></td>
</tr>
<tr>
<td width="50%" align="center"><a href="docs/screenshots/03-channels.jpg"><img src="docs/screenshots/03-channels.jpg" alt="Channels"></a><br><sub>Channels</sub></td>
<td width="50%" align="center"><a href="docs/screenshots/03b-channel-page.jpg"><img src="docs/screenshots/03b-channel-page.jpg" alt="Channel page"></a><br><sub>Channel page</sub></td>
</tr>
<tr>
<td width="50%" align="center"><a href="docs/screenshots/04-playlists.jpg"><img src="docs/screenshots/04-playlists.jpg" alt="Playlists"></a><br><sub>Playlists</sub></td>
<td width="50%" align="center"><a href="docs/screenshots/05-history.jpg"><img src="docs/screenshots/05-history.jpg" alt="Watch history"></a><br><sub>Watch history</sub></td>
</tr>
</table>

### Parent mode
<table>
<tr>
<td width="50%" align="center"><a href="docs/screenshots/07-parent-pin.jpg"><img src="docs/screenshots/07-parent-pin.jpg" alt="PIN screen"></a><br><sub>PIN screen</sub></td>
<td width="50%" align="center"><a href="docs/screenshots/08-parent-theme.jpg"><img src="docs/screenshots/08-parent-theme.jpg" alt="Theme and colour"></a><br><sub>Theme and colour</sub></td>
</tr>
<tr>
<td width="50%" align="center"><a href="docs/screenshots/09-parent-channels.jpg"><img src="docs/screenshots/09-parent-channels.jpg" alt="Manage channels"></a><br><sub>Manage channels</sub></td>
<td width="50%" align="center"><a href="docs/screenshots/10-parent-settings.jpg"><img src="docs/screenshots/10-parent-settings.jpg" alt="Settings"></a><br><sub>Settings</sub></td>
</tr>
<tr>
<td width="50%" align="center"><a href="docs/screenshots/11-parent-language.jpg"><img src="docs/screenshots/11-parent-language.jpg" alt="24 languages"></a><br><sub>24 languages</sub></td>
<td width="50%" align="center"><a href="docs/screenshots/06-about.jpg"><img src="docs/screenshots/06-about.jpg" alt="About"></a><br><sub>About</sub></td>
</tr>
</table>

### Themes and phone layout
<table>
<tr>
<td width="50%" align="center"><a href="docs/screenshots/12-theme-safari.jpg"><img src="docs/screenshots/12-theme-safari.jpg" alt="Safari theme"></a><br><sub>Safari theme</sub></td>
<td width="50%" align="center"><a href="docs/screenshots/13-theme-pink.jpg"><img src="docs/screenshots/13-theme-pink.jpg" alt="Fairy garden with a pink colour"></a><br><sub>Fairy garden with a pink colour</sub></td>
</tr>
</table>
<p align="center"><img src="docs/screenshots/14-phone.jpg" width="260" alt="Phone layout"><br><sub>Phone layout</sub></p>

<sub>Screenshots were taken in a browser preview of the app. Video thumbnails, channel names and logos belong to their owners.</sub>

## Install
**[Download ByTube-v3.4.apk](https://github.com/bayhaqy/ByTube/releases/download/v3.4/ByTube-v3.4.apk)**

### Android TV, without a computer
1. Download the APK on a computer or phone and copy it to a USB stick.
2. On the TV open Settings, then Security (or Apps), and allow "Unknown sources" for your file manager.
3. Plug in the USB stick, open the file manager, select the APK and choose Install.
4. Open ByTube, press **Parents**, enter `1234`, then **change the PIN**.
5. To turn the TV off automatically: in Parent mode open **Settings**, choose "Allow turning TV off" and enable ByTube under Accessibility. Some TVs hide this screen.

### Phone or tablet
1. Tap the download button on your phone.
2. Open the file, allow installs from that source when asked, then tap Install.
3. Open ByTube and change the PIN (default `1234`).

### From a computer (ADB)
1. On the TV: Settings, About, press "Build number" 7 times, then enable USB/network debugging in Developer options.
2. Install Android platform-tools on a computer on the same network.
3. Run `adb connect TV_IP:5555`, accept the prompt on the TV, then `adb install -r ByTube-v3.4.apk`.
4. **Turn debugging off afterwards.** An open port 5555 lets other devices on your network control the TV.

### With Claude Code, Codex or another coding agent
The computer running the agent must be on the same local network as the TV. Enable debugging as above, then give the agent this prompt:

```
Install ByTube on my Android TV at TV_IP. Download
https://github.com/bayhaqy/ByTube/releases/download/v3.4/ByTube-v3.4.apk
verify its SHA-256 is d3ddc73ef310b9f87a77aaa91f772d9fdd39599510ceb00b2d0ade45adf66faf,
run adb connect TV_IP:5555 (I will accept the prompt on the TV), then adb install -r the APK and launch
io.github.bayhaqy.bytute/.MainActivity. Do not change other settings or remove other apps.
Remind me to turn debugging off when done.
```

SHA-256: `d3ddc73ef310b9f87a77aaa91f772d9fdd39599510ceb00b2d0ade45adf66faf`

## Requirements and limits
- Android 5.0 or newer, with internet access. Phone and tablet layouts have only been checked in a browser.
- Playback and data depend on YouTube and can stop working if YouTube changes.
- Subtitles and qualities depend on each video. Translations of the interface were not reviewed by native speakers.
- Approving a channel is not reviewing every video. Review the default channel list and check what your child watches.

## Disclaimer
Personal, non-commercial project. Not affiliated with or endorsed by YouTube or Google. YouTube is a trademark of Google LLC. Channel names and logos belong to their owners. Use at your own risk; you are responsible for complying with the terms of the services you access.

## Follow
[GitHub](https://github.com/bayhaqy) · [Threads](https://www.threads.com/@achmad_bayhaqy) · [Instagram](https://www.instagram.com/achmad_bayhaqy)
