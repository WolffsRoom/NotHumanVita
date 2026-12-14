<h1 align="center">No, I'm not a Human · PS Vita</h1>

<p align="center">
  <a href="assets/Vita_Screen.png"><img src="assets/Vita_Screen.png" alt="No, I'm not a Human artwork presented on a PlayStation Vita" width="900"></a>
</p>

<p align="center"><strong>Unofficial PlayStation Vita port by Wolff's Room</strong></p>

<p align="center">
  <a href="https://github.com/WolffsRoom/NotHumanVita/releases">Releases</a> ·
  <a href="https://github.com/WolffsRoom/NotHumanVita/issues">Report a bug</a> ·
  <a href="https://store.steampowered.com/app/3180070/No_Im_not_a_Human/">Original game on Steam</a>
</p>

<div align="center">
  <a href="https://github.com/WolffsRoom/NotHumanVita/releases/latest"><img src="https://img.shields.io/github/v/release/WolffsRoom/NotHumanVita?style=for-the-badge&color=brightgreen&logo=github" alt="Latest public release"></a>
  <a href="https://github.com/WolffsRoom/NotHumanVita/releases"><img src="https://img.shields.io/github/downloads/WolffsRoom/NotHumanVita/total?style=for-the-badge&color=blue&logo=github" alt="Downloads"></a>
  <br>
  <img src="https://img.shields.io/badge/SOURCE-WINDOWS%20PC-0078D4?style=for-the-badge" alt="Source Windows PC">
  <img src="https://img.shields.io/badge/PLATFORM-PS%20VITA-003791?style=for-the-badge&logo=playstation&logoColor=white" alt="Platform PS Vita">
  <img src="https://img.shields.io/badge/ENGINE-UNITY%202018.2.19f1-222222?style=for-the-badge&logo=unity&logoColor=white" alt="Unity 2018.2.19f1">
  <br>
</div>

## About

When someone knocks at night, you have to decide who to let inside. The port brings the original game's first-person exploration, conversations and visitor encounters to a native PlayStation Vita build.

The project uses Unity 2018.2.19f1 and IL2CPP for PSP2. It adapts the controls, interface and rendering to the Vita's 960 × 544 screen and memory budget.

## Current status

| Item | Status |
| --- | --- |
| Build | Alpha, with testing on physical hardware in progress |
| Title ID | `NHVT00001` |
| Vita3K | The intro, entry into the house, window view, room cursor and first morning passed scripted tests. The neighbor appeared in the kitchen and his conversation completed. |
| Video playback | The intro and 11 endings are encoded as H.264/AAC MP4 at 512 × 288 and 24 FPS for `sceAvPlayer`. The full intro and a 25-second excerpt from one ending passed playback tests with Vita3K's implementation of the module. |

The full campaign and all ending routes still need end-to-end testing. On physical hardware, testing is focused on video performance, touch targets and the 3D sequence when a Visitor enters the house.

## Screenshots

<table>
  <tr>
    <td align="center"><a href="assets/Prints/Tela%20Inicial.png"><img src="assets/Prints/Tela%20Inicial.png" alt="Main menu in Brazilian Portuguese" width="300"></a><br><sub>Main menu</sub></td>
    <td align="center"><a href="assets/Prints/Cen%C3%A1rio%203D.png"><img src="assets/Prints/Cen%C3%A1rio%203D.png" alt="First-person view of the hallway at night" width="300"></a><br><sub>Inside the house</sub></td>
    <td align="center"><a href="assets/Prints/Visitante.png"><img src="assets/Prints/Visitante.png" alt="A Visitor seen through the peephole" width="300"></a><br><sub>Peephole</sub></td>
  </tr>
  <tr>
    <td align="center"><a href="assets/Prints/Janela%202.png"><img src="assets/Prints/Janela%202.png" alt="Looking outside through a window at night" width="300"></a><br><sub>Window view</sub></td>
    <td align="center"><a href="assets/Prints/Cole%C3%A7%C3%A3o.png"><img src="assets/Prints/Cole%C3%A7%C3%A3o.png" alt="Character collection screen" width="300"></a><br><sub>Collection</sub></td>
    <td align="center"><a href="assets/Prints/Settings.png"><img src="assets/Prints/Settings.png" alt="Audio, language and control settings" width="300"></a><br><sub>Settings</sub></td>
  </tr>
</table>

<details>
  <summary>Additional gameplay screenshot · spoiler</summary>
  <br>
  <a href="assets/Prints/Matar.png"><img src="assets/Prints/Matar.png" alt="Confrontation with a character inside the house" width="480"></a>
</details>

## Controls

| Input | Action |
| --- | --- |
| <img src="assets/Glifos_PSVita/VitaLeftStick.png" alt="Left stick" height="24"> Left stick | Move in the house. Navigate menus. |
| <img src="assets/Glifos_PSVita/VitaRightStick.png" alt="Right stick" height="24"> Right stick | Look around in 3D. Move the cursor in 2D views. Tune the radio. |
| <img src="assets/Glifos_PSVita/VitaCross.png" alt="Cross" height="24"> Cross | Interact, confirm a choice and skip cutscenes. |
| <img src="assets/Glifos_PSVita/VitaSquare.png" alt="Square" height="24"> Square | Listen and advance dialogue. |
| <img src="assets/Glifos_PSVita/VitaCircle.png" alt="Circle" height="24"> Circle | Go back, cancel or leave a close-up. |
| <img src="assets/Glifos_PSVita/VitaTriangle.png" alt="Triangle" height="24"> Triangle | Show instructions where available. |
| <img src="assets/Glifos_PSVita/VitaStart.png" alt="START" height="24"> START | Pause and resume. |
| <img src="assets/Glifos_PSVita/VitaDpad.png" alt="D-pad" height="24"> D-pad | Navigate menus. |
| Front touchscreen | Tap objects or menu options. The cursor hides while touch is in use. |

The Controls menu has separate sensitivity settings for the 3D camera and the 2D room cursor.

## Vita adaptations

- PlayStation button prompts sit above the vignette so they stay visible in dark scenes.
- The peephole has a curved lens effect and a green night grade. The TV uses a lighter CRT effect.
- The 3D scenes target 30 FPS. Texture sizes and render targets are adjusted to fit the Vita's memory budget.
- The intro includes a fallback for emulator profiles where `sceAvPlayer` is unavailable.

## Installation

There is no public build yet. Check [GitHub Releases](https://github.com/WolffsRoom/NotHumanVita/releases) for availability.

If you have a diagnostic VPK, transfer it to your Vita and install it with VitaShell, then launch the game from LiveArea. For an emulator test, install the VPK through Vita3K.

When [reporting a bug](https://github.com/WolffsRoom/NotHumanVita/issues), include the build name, the scene or action that triggers it, and whether you tested on a Vita, PS TV or Vita3K. Diagnostic builds write a log to `ux0:/data/NHVT00001/player-diagnostic.log`.

## Tools and development workflow

| Tool | Role |
| --- | --- |
| Unity 2018.2.19f1 and IL2CPP | Adapt the Unity project and compile the player for PSP2. |
| PSP2 SDK 3.570 | Compile and link native Vita code, including the bridge to `sceAvPlayer`. |
| PowerShell and Python | Prepare game data, apply compatibility patches, run builds and package the VPK with its LiveArea assets. |
| FFmpeg | Encode cutscenes as H.264 video and AAC audio in MP4 containers. |
| Vita3K and PS Vita | Run scripted regression tests in the emulator and check performance, controls and stability on hardware. |

The workflow starts from the Windows version of the game. The Vita project adapts the shaders, controls and memory usage before compiling the native player and packaging a diagnostic VPK. Scripted Vita3K runs cover scenes such as the intro and the first night. Physical Vita testing covers behavior the emulator cannot confirm, including touchscreen interaction and video performance.

## Folder structure

### Public project page

The README uses this layout for its cover, screenshots and control glyphs.

```text
NotHumanVita/
├── README.md
└── assets/
    ├── Vita_Screen.png
    ├── Prints/
    └── Glifos_PSVita/
```

### Local development workspace

| Folder | Contents |
| --- | --- |
| `backport/Unity2018PSP2/` | Unity project adapted for the Vita. |
| `backport/RecoveredCode/` | C# compatibility code for systems such as input and video. |
| `assets/LiveArea/` | LiveArea artwork and launch assets. |
| `tools/` | Build, patching, video conversion and packaging scripts. |
| `build/` | Generated VPKs and diagnostic builds. |
| `logs/` | Build records, emulator test reports and hardware diagnostics. |

## Credits

- **Original game** developed by Trioskaz and published by CRITICAL REFLEX. [Steam page](https://store.steampowered.com/app/3180070/No_Im_not_a_Human/)
- **Vita port** by [Wolff's Room](https://github.com/WolffsRoom).
- **Acknowledgements** to [xob0t](https://github.com/xob0t).

## AI Notice

AI tools assisted with code analysis, compatibility fixes, build scripts, log analysis and documentation. Wolff's Room oversees integration, reviews the changes and decides what to release. The status section records which parts of the port have been tested.

## Disclaimer

This is an independent, unofficial fan project. It operates separately from Trioskaz, CRITICAL REFLEX, Sony Interactive Entertainment and Unity.

The original game's characters, artwork, dialogue, music and other content belong to their respective rights holders. Please support the original developers through the [official Steam release](https://store.steampowered.com/app/3180070/No_Im_not_a_Human/).
