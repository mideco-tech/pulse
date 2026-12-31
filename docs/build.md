# Build Pulse T110 RC2a

[Overview](../README.md) · [Release and downloads](https://github.com/mideco-tech/pulse/releases/tag/t110-rc2a) · [Console testing](testing.md) · [По-русски](build.ru.md)

## 1. Check whether your project is compatible

RC2a needs an existing C++ project. Your project root must contain one of the C++ layouts below and exactly one effects folder. The game installation or launcher alone is insufficient. Only use files you have the right to use and adapt.

| Input | Path relative to the project root |
|---|---|
| Desktop C++, FH1-ReImagined 0.5.0 | `build/forza-recomp/generated/`, 608 files |
| Or native T110 C++ | `app/generated/`, 631 files |
| Effects for either profile | `media/` or `game/media/` with `shaders` and `tracks`, 371 effects |

The builder checks file contents. A version label or file count alone cannot confirm compatibility. If you only have the game, wait for an update to these requirements. Installing Docker will not create the missing project.

## 2. Download and verify

Under **Assets** on the [T110 RC2a release page](https://github.com/mideco-tech/pulse/releases/tag/t110-rc2a), save [Pulse-Builder-T110-RC2a.zip](https://github.com/mideco-tech/pulse/releases/download/t110-rc2a/Pulse-Builder-T110-RC2a.zip) and [its checksum](https://github.com/mideco-tech/pulse/releases/download/t110-rc2a/Pulse-Builder-T110-RC2a.zip.sha256) in the same directory. Run the command for your system there.

**Expected ZIP SHA-256** – `854b7386e8efe3cb69ab91573364aed28516687cee6463f7150e30d9353d4905`. Letter case does not matter. If the hash differs, do not run the files.

Windows PowerShell

```powershell
(Get-FileHash -Algorithm SHA256 .\Pulse-Builder-T110-RC2a.zip).Hash
```

macOS

```sh
shasum -a 256 Pulse-Builder-T110-RC2a.zip
```

Linux

```sh
sha256sum -c Pulse-Builder-T110-RC2a.zip.sha256
```

## 3. Check your files before installing Docker

Extract the entire ZIP. Install Python 3.11 or later. Start the builder from the extracted directory.

| Host | Start |
|---|---|
| Windows | `Pulse Builder.cmd` |
| macOS, experimental | `sh "Pulse Builder.command"` |
| Linux, experimental | `sh "Pulse Builder.sh"` |

The desktop interface opens locally in your browser and uses Russian labels. Keep its address private. Set **Папка проекта** (project folder) to the root from step 1. Paste the path if the folder picker is unavailable. Select **Проверить файлы** (check files). This works offline. If it finds effects but no C++, verify that you selected the prepared project's data directory.

## 4. Build the application

- Install Git and local Docker with Buildx and Linux containers. Apple Silicon needs `linux/amd64` support. The first run downloads tools and open-source dependencies.
- We recommend 8 GiB of RAM and 30 GiB of free space for Docker, plus at least 3 GiB for temporary files, cache and output. On a 16 GiB host start with two workers under **Потоки**.
- Under **Куда сохранить** (output folder), choose an empty local directory outside the project, builder and cache. Use a file system with hard links such as NTFS, APFS or ext4.
- Keep **Без сети** (offline) unchecked on the first run. Select **Собрать NRO** (build NRO). Keep the terminal open until the build finishes. Save `pulse-t110.nro` and `build-report.json` together and keep them private.

After an interruption, if **Продолжить** (resume) appears, keep the same inputs and use an empty output folder in the current session. Closing the builder may remove the option to resume. If cleanup fails, check `Kit/README.md` in the archive. Temporary volumes can contain private files.

## 5. Check on Switch 2

1. Close the app and back up `/switch/pulse/`. T110 builds share saves, settings and cache. Check for free space and write access.
2. On a system already set up for homebrew, copy your personal output as `/switch/pulse-t110-rc2a.nro`. Keep older builds separate. The builder does not write to the card.
3. Keep the complete resources from your own copy in `/switch/pulse/game_root/` with the original directory layout. If you already use a complete `/switch/game_root/`, keep it and avoid creating a second empty folder.
4. Choose **Pulse T110 RC2a TEST**. Wait for pipeline preparation and the intro videos. Leave frame generation off for the first drive. While parked, hold **L + R** and press **+**. The Pulse menu does not pause a race.

[Known limitations and feedback](testing.md). Keep your NRO, game code, assets, work volumes and full logs private.
