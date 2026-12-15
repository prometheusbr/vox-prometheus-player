<div align="center">

# Client Musics

**Play your own music in Brookhaven RP, streamed from GitHub and heard only by you.**

![Lua](https://img.shields.io/badge/Lua-Roblox-7C5CFF?style=for-the-badge&logo=lua&logoColor=white)
![Game](https://img.shields.io/badge/Game-Brookhaven_RP-F472B6?style=for-the-badge)
![Audio](https://img.shields.io/badge/Audio-MP3-40CE8E?style=for-the-badge)
![Mobile](https://img.shields.io/badge/Mobile-friendly-F7BE55?style=for-the-badge)

</div>

---

## Overview

**Client Musics** is the tab of Brookhaven ID Player that plays **local** music. Unlike IDs sent to the game, the audio runs only on your client: no other player can hear it, and the track does not need to exist in the Roblox audio catalog or pass moderation.

Tracks are plain `.mp3` files hosted on GitHub. Each one is downloaded once, saved in your executor's workspace folder and reused on later runs.

---

## How it works

```
GitHub (.mp3)  ->  one-time download  ->  executor workspace  ->  local asset  ->  plays only for you
```

1. Pick a track from the playlist and tap **Play**.
2. The file is downloaded if it is not saved yet.
3. The audio is loaded as a local asset and played with your chosen effects.

---

## Controls

| Control | Range | Description |
|---|---|---|
| **Volume** | 0 to 10 | Playback volume |
| **Pitch** | 0.5x to 2x | Shifts the tone of the track |
| **Reverb** | on / off | Echo effect with a hall-like feel |
| **Nightcore** | on / off | Faster and higher-pitched playback (1.25x) |
| **Loop** | on / off | Repeats the current track |
| **Stop** | button | Stops playback |

Every adjustment applies in real time, even while a track is playing. The **Now playing** panel shows the current state: loading, playing or failed to load.

---

## Hosting your tracks

1. Upload your `.mp3` file to a GitHub repository.
2. Open the file on GitHub and click **Raw**.
3. Copy the address. It must start with `raw.githubusercontent.com`.

Use the **Raw** link only. A regular GitHub file link returns an HTML page instead of audio, and the player rejects it.

For the best experience, keep files in **MP3** format and at a moderate size. Large files take longer on the first download.

---

## Executor requirements

| Function | Purpose |
|---|---|
| `writefile` | Saves the downloaded `.mp3` |
| `isfile` | Checks whether a track was already downloaded |
| `getcustomasset` | Turns the local file into playable audio |
| `game:HttpGet` | Downloads the file from GitHub |

If your executor is missing any of these, the script shows a notification and the tab cannot play tracks.

---

## Tips

- Pair it with **Mute GameSounds** in the Settings tab to hear only your own music.
- **Nightcore** and **Pitch** stack: Nightcore speeds the track up and Pitch adjusts the tone on top of it.
- The first Play of each track is slower because of the download. Later plays start instantly.

---

## Troubleshooting

<details>
<summary><b>"the link is not an audio file"</b></summary>

The link does not point to a real audio file. Make sure it is the **Raw** link and that the file is a valid MP3.
</details>

<details>
<summary><b>"executor without getcustomasset / writefile"</b></summary>

Your executor does not support the functions needed to play local files. Switch to an executor that supports them to use Client Musics.
</details>

<details>
<summary><b>The track did not change after I replaced the file on GitHub</b></summary>

The old file is still cached in your executor's workspace folder. Delete the matching cached `.mp3` file there, or host the updated track under a new file name.
</details>

<details>
<summary><b>The audio is too quiet</b></summary>

Volume goes up to 10. Raise the **Volume** slider and check that your device volume is not muted.
</details>

---

## Disclaimer

This project is **unofficial** and is not affiliated with Roblox Corporation or the creators of Brookhaven RP. Third-party scripts may violate the Roblox Terms of Use. Use at your own risk.

---

<div align="center">

Made by **Web_Julio9**

</div>
