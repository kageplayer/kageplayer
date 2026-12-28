![Kage Player — A free Android player for your own Emby or Jellyfin server](assets/kage-player.png)

**[Kage Player 1.0.0-rc.9](https://github.com/kageplayer/kageplayer/releases/tag/v1.0.0-rc.9)** is the current Android prerelease (build 26).

[Download the signed APK](https://github.com/kageplayer/kageplayer/releases/download/v1.0.0-rc.9/kage-player-v1.0.0-rc.9.apk) · [SHA-256 checksums](https://github.com/kageplayer/kageplayer/releases/download/v1.0.0-rc.9/checksums.txt) · [License notice and written offer](https://github.com/kageplayer/kageplayer/releases/download/v1.0.0-rc.9/NOTICE.txt)

**Lower your TV or receiver volume before playing.** PCM playback gain is fixed at 100%. Use the system media volume to adjust the level.

RC9 uses Kage Engine on TV and phones. HDR and Dolby Vision are unsupported. HEVC playback is limited on Android 8 and 9. If you rely on these formats, stay on RC8 for now.

[RC8](https://github.com/kageplayer/kageplayer/releases/tag/v1.0.0-rc.8), [RC7](https://github.com/kageplayer/kageplayer/releases/tag/v1.0.0-rc.7), [RC6](https://github.com/kageplayer/kageplayer/releases/tag/v1.0.0-rc.6), [RC5](https://github.com/kageplayer/kageplayer/releases/tag/v1.0.0-rc.5), [RC4](https://github.com/kageplayer/kageplayer/releases/tag/v1.0.0-rc.4), [RC3](https://github.com/kageplayer/kageplayer/releases/tag/v1.0.0-rc.3) and [RC2 downloads](https://github.com/kageplayer/kageplayer/releases/tag/v1.0.0-rc.2) remain available.

Kage Player is a free, closed-source video player for Android. Connect to your own **Emby or Jellyfin server** to watch your library. Kage Player includes no media, shows no ads and requires no separate Kage account.

RC9 plays embedded subtitles and external tracks from your media server. Online subtitle search and downloads have been removed. Valid original subtitles cached by earlier versions remain available locally.

## Watching on TV or a phone

- Browse with a remote, open a title and return to the same poster.
- Pin playback information to check frame rate and audio output. The chart shows interpolation completion and estimated output fps.
- Experimental frame interpolation is off by default on new installs. At normal speed, Auto adjusts to your display and playback load. H.264 High 10 playback disables interpolation.
- Adjust the five-band EQ, dialogue enhancement and smart volume for PCM playback.
- Resume an episode from Continue Watching.
- Choose the source, audio track and subtitles together, then press OK once.
- On an Android phone, swipe through your library in landscape.

## What you need

- An Android TV, Android TV box, Android-based Fire TV or Android phone with an ARM processor and Android 8.0 or later. Tablets haven’t been tested.
- Access to your Emby or Jellyfin server and your sign-in details. Enter those details only in the player.

The interface supports English, 简体中文, 繁體中文, 日本語, Español and Deutsch.

## Software and licensing

Kage Player is free to use. Its original application code is closed source.
The source archives GitHub generates here contain this public repository's files.
They do not contain the Android application source.

Kage Player uses FFmpeg under LGPL 2.1 or later. [Request the matching source and relinking materials free of charge](https://github.com/kageplayer/kageplayer/issues/new?template=lgpl_materials.yml). Include your Kage Player version. The written offer is valid for at least three years from receipt of your copy.

Third-party licenses and any rights previously granted remain in effect.
See [software and third-party notices](NOTICES.md) for details.

## Feedback

This repository hosts releases and tracks feedback. The application source code is private.

[Search existing issues](https://github.com/kageplayer/kageplayer/issues?q=is%3Aissue) first. If someone has reported the same problem, add your findings there.

| What would you like to do? | What helps |
| --- | --- |
| [Report a bug](https://github.com/kageplayer/kageplayer/issues/new?template=bug_report.yml) | Include your device, app version and steps to reproduce. |
| [Request a feature](https://github.com/kageplayer/kageplayer/issues/new?template=feature_request.yml) | Describe what you were trying to do and where you got stuck. |

**Issues are public.** Sign in to GitHub to post. Remove server addresses, credentials, device identifiers, private media details and raw logs. Avoid posting sensitive security details in public issues.
