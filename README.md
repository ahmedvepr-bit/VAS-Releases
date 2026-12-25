# V AI Studio (VAS)

[العربية](README.ar.md)

VAS is a free AI studio for Windows that runs on your own graphics card. It writes scripts, makes narrated videos, edits your footage, creates pictures, clips and songs, helps with code, and plans marketing. The interface and the content are in Arabic and English.

![VAS](docs/images/home_en.png)

## What it does

| Tab | What you get |
|---|---|
| New Video | A narrated video or Short from an idea: script, voice, pictures, captions, music, thumbnail, title and tags |
| Studio | Pictures, and short AI clips from a description or from your own picture |
| Music | Songs and background music, and a library with licence notes |
| Marketing | A market study with sources, a campaign with a calendar, and the profit of your ads |
| Pro Edit, Copy Style | Edits raw footage, with a timeline; copies the rhythm and colours of an example |
| Chat, Agent, Code | A local assistant that searches the web, uses skills, and proposes code changes you apply or reject |

## What stays on your computer

The models run locally. VAS goes online to search the web, download models, fetch stock pictures and use the online voices; the Offline button stops all of it. Paid services are off, and each paid call asks you first. Nothing is published until you press Publish.

## Requirements

- Windows 10 or 11, 64-bit
- A graphics card: see the table below. An NVIDIA card with 8 GB or more runs everything
- 32 GB of memory recommended
- Needed parts: 16.5 GB download, 21 GB on disk. Every AI model: 63 GB download, 70 GB on disk. Keep 10 GB more free

| Graphics card | Chat, scripts, code | Making and editing videos | Songs | Pictures and AI video |
|---|---|---|---|---|
| NVIDIA with 16 GB | Yes | Yes | Yes | Yes |
| NVIDIA with 12 GB | Yes | Yes | Yes, slower | Yes, may be slower |
| NVIDIA with 8 to 11 GB | Yes, smaller model | Yes | Yes, slower | Yes, slower |
| NVIDIA with 6 GB | Yes, smaller model | Yes | Yes, slower | No |
| AMD, Intel, older NVIDIA, no card | Yes, slower | Yes, slower | No | No |

"NVIDIA" means GTX 16, RTX 20 or newer. Only an RTX 5060 Ti with 16 GB was tested as a real card; the other rows were measured on it with less memory or with the card hidden.

## Install

1. Download `VAS_Setup.exe` from the Releases page and compare its SHA-256 with the one in the release notes.
2. Run it and choose a folder. Windows may warn about an unknown publisher, because the file is not signed.
3. On the first start the Setup Wizard checks the computer and shows every download with its size and licence. Choose what you need.

Step by step with pictures: [docs/install.md](docs/install.md)

## Your first video

1. Open **New Video** and write one sentence, for example "Three facts about the deep sea".
2. Choose where you will post it, the language and the voice.
3. Press **Make the whole video**. To read and change the script first, press **Next: Script** instead.
4. Watch it, then press **Open folder** to find the video, the thumbnail and the texts.

## Remove it

Settings > About > Uninstall VAS, or Windows "Installed apps". It shows what will be deleted first, including your videos in the output folder.

## Safety

- The Thermal Guard pauses all graphics work at 75 °C.
- The browser agent and the Windows agent are off until you switch them on. They never type passwords, and Ctrl+Alt+Esc stops them.
- Pictures and clips pass a safety check.

## Licences

Copyright (c) 2026 Ahmed Abd Elaziz (Valentino). All rights reserved. VAS is free to use, but it is not open source: see [LICENSE.txt](LICENSE.txt).

The parts VAS contains or downloads are listed in [THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md).
