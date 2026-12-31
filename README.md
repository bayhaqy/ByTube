# ByTube

A kid-friendly video app for Android TV, phones and tablets. Children only see the channels and playlists a parent has approved.

[Bahasa Indonesia](README.id.md) · [Changelog](CHANGELOG.md) · Download: **ByTube-v3.4.apk**

## The concern
My six-year-old likes watching videos on TV, but open video apps can lead anywhere: unsuitable content, ads, and no natural stopping point.

## The solution
- Only parent-approved channels and playlists, including search and recommendations
- Parent mode behind a PIN: manage channels, daily time limit, theme, language, quality
- Optional: turn the TV off when time is up (uses an Accessibility service that only turns the screen off)
- Parents can still open regular YouTube
- 24 languages, 13 painted themes and 26 colours, history, subtitles

## Install on an Android TV (no computer)
1. Download `ByTube-v3.4.apk` from this page onto a USB stick.
2. On the TV open Settings, then Security (or Apps), and allow "Unknown sources" for your file manager.
3. Plug in the USB stick, open the file manager, select the APK and choose Install.
4. Open ByTube, press Parents, enter `1234`, then **change the PIN**.
5. To turn the TV off automatically: in Parent mode choose "Allow turning TV off" and enable ByTube under Accessibility. Some TVs hide this screen.

## Install on a phone or tablet
1. Open this page on the phone and download the APK.
2. Open the file, allow installs from that source when asked, then tap Install.
3. Open ByTube and change the PIN (default `1234`).

## Install from a computer (ADB)
1. On the TV: Settings, About, press "Build number" 7 times, then enable USB/network debugging in Developer options.
2. Install Android platform-tools on a computer on the same network.
3. Run `adb connect TV_IP:5555`, accept the prompt on the TV, then `adb install -r ByTube-v3.4.apk`.
4. **Turn debugging off afterwards.** An open port 5555 lets other devices on your network control the TV.

## Install with Claude Code, Codex or another coding agent
The computer running the agent must be on the same local network as the TV. Enable debugging as above, then give the agent this prompt:

```
Install ByTube on my Android TV at TV_IP. Download ByTube-v3.4.apk from this repository's page,
verify its SHA-256 is d3ddc73ef310b9f87a77aaa91f772d9fdd39599510ceb00b2d0ade45adf66faf,
run adb connect TV_IP:5555 (I will accept the prompt on the TV), then adb install -r the APK and launch
io.github.bayhaqy.bytute/.MainActivity. Do not change other settings or remove other apps.
Remind me to turn debugging off when done.
```

## Requirements and limits
- Android 5.0 or newer. Tested on one Android TV (Android 11). Phone and tablet layouts were only checked in a browser.
- Needs internet. Playback and data depend on YouTube and can stop working if YouTube changes.
- Subtitles and qualities depend on each video.
- Approving a channel is not reviewing every video. Please check what your child watches.

## Disclaimer
Personal, non-commercial project. Not affiliated with or endorsed by YouTube or Google. YouTube is a trademark of Google LLC. Channel names and logos belong to their owners. Use at your own risk; you are responsible for complying with the terms of the services you access.

SHA-256: `d3ddc73ef310b9f87a77aaa91f772d9fdd39599510ceb00b2d0ade45adf66faf`

## Follow
[GitHub](https://github.com/bayhaqy) · [Threads](https://www.threads.com/@achmad_bayhaqy) · [Instagram](https://www.instagram.com/achmad_bayhaqy)
