# Build Pulse T110 RC2a

[Overview](../README.md) · [Release and downloads](https://github.com/mideco-tech/pulse/releases/tag/t110-rc2a) · [Console testing](testing.md) · [По-русски](build.ru.md)

## 1. Where to get the C++ project and which folder to choose

**No programming is required.** The FH1-ReImagined launcher creates the C++ files on your computer when you build the PC version of the game. Pulse Builder RC2a uses those files. Neither the Pulse archive nor the launcher source on GitHub contains a ready-made copy of the game. Use your own copy and only materials you have the right to use and adapt.

### If you already built the PC version

In [FH1-ReImagined 0.5.0](https://github.com/FH1-ReImagined/ForzaHorizon1-ReImagined/releases/tag/v0.5.0), go to **Setup** and click **Open** under **Game and save folder**. If the folder contains both paths in the example below, skip to step 2. You can reuse the existing build.

### If you only have the game

1. Get the [FH1-ReImagined 0.5.0 launcher](https://github.com/FH1-ReImagined/ForzaHorizon1-ReImagined/releases/tag/v0.5.0) for your PC. On Windows you can also use `ForzaHorizon1-ReImagined-0.5.0-Windows-x64.zip`.
2. Follow the [launcher instructions](https://github.com/FH1-ReImagined/ForzaHorizon1-ReImagined/blob/v0.5.0/README.md#install-with-the-launcher) to select your copy of Forza Horizon (2012) under **Setup**, **Game files**. We tested RC2a with the base game **without Title Update 4 (TU4)**. If you play with TU4, keep your current installation and use a separate data folder for the base game.
3. Click **Build** and wait for **Built**. You can skip **Prebuild shaders** and go straight to Pulse without playing on the PC. In **Setup**, click **Open** under **Game and save folder**.

### Windows example

If the launcher opens `D:\FH1`, check for these two folders.

```text
D:\FH1\build\forza-recomp\generated\
D:\FH1\game\media\
```

Set **Папка проекта** (project folder) to **`D:\FH1`**, substituting your own path. Selecting just `game` finds the effects but misses the C++ files. Selecting just `generated` misses the effects.

- **Missing generated folder.** The launcher's **Free disk space** action deletes intermediate files even though the game still runs on PC. Use **Rebuild** in **Setup** for the base game. A folder named `generated_tu4` belongs to a different build. Renaming it will not work.
- **Your media folder is elsewhere.** This can happen with **Use this folder**. Create a separate folder such as `D:\PulseInput`. Copy in both `build/forza-recomp/generated/` and `media/`, preserving those paths. In this example, select `D:\PulseInput` in Pulse. Keep the originals in place. Include only one effects folder.

### What Pulse checks

| Input | Path relative to the project root |
|---|---|
| Desktop C++, FH1-ReImagined 0.5.0 | `build/forza-recomp/generated/`, 608 files |
| Or native T110 C++ | `app/generated/`, 631 files |
| Effects for either profile | `media/` or `game/media/` with `shaders` and `tracks`, 371 effects |

The builder checks the contents of the required files. Other build files may also be present. Use the result of **Проверить файлы** in step 3 to confirm compatibility before installing Docker for Pulse.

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

The desktop interface opens locally in your browser and uses Russian labels. Keep its address private. Set **Папка проекта** (project folder) to the root from step 1. Paste the path if the folder picker is unavailable. Select **Проверить файлы** (check files). This works offline. Look for **Проверка пройдена** (check passed). For an FH1-ReImagined 0.5.0 project, **Файлы C++** (C++ files) should show **608**.

## 4. Build the application

- Install Git and local Docker with Buildx and Linux containers. Apple Silicon needs `linux/amd64` support. The first run downloads tools and open-source dependencies.
- We recommend 8 GiB of RAM and 30 GiB of free space for Docker, plus at least 3 GiB for temporary files, cache and output. On a 16 GiB host start with two workers under **Потоки**.
- Under **Куда сохранить** (output folder), choose an empty local directory outside the project, builder and cache. Use a file system with hard links such as NTFS, APFS or ext4.
- Keep **Без сети** (offline) unchecked on the first run. Select **Собрать NRO** (build NRO). Keep the terminal open until the build finishes. Save `pulse-t110.nro` and `build-report.json` together and keep them private.

After an interruption, if **Продолжить** (resume) appears, keep the same inputs and use an empty output folder in the current session. Closing the builder may remove the option to resume. If cleanup fails, check `Kit/README.md` in the archive. Temporary volumes can contain private files.

## 5. Where to copy files on Switch 2

Use a Switch 2 with KaiHEN set up. Close the game. If the card already has a `/switch/pulse/` folder, back it up first. All T110 builds share a profile, cache and settings.

**The builder creates two files on your computer. Only the NRO goes on the card.** You also need the complete game data. The builder does not write to the card.

| File or folder on your computer | Destination on the microSD card |
|---|---|
| `pulse-t110.nro` in your output folder | Copy it as `/switch/pulse-t110-rc2a.nro`. This name helps keep RC2a separate from other builds. |
| `build-report.json` | Keep this build report on your computer. |
| All the files and folders in the game directory containing both `default.xex` and `media` | Copy the **contents** to `/switch/pulse/game_root/`, keeping the directory structure. In the example in step 1, the source is `D:\FH1\game\`. |
| `Lossless.dll` from your own licensed copy of Lossless Scaling | Optional for LSFG frame generation. Place it at `/switch/pulse/lsfg/Lossless.dll`. Skip this file if you do not use LSFG. |

If you prepared a separate `D:\PulseInput` folder with just the C++ files and effects, use the **complete original game folder** for this step. Leave `generated`, `build`, the builder ZIP and the desktop tools on your computer.

On a new card, the layout starts at the root of the microSD card. Only some of the game files are shown here.

```text
switch/
├── pulse-t110-rc2a.nro
└── pulse/
    ├── game_root/
    │   ├── default.xex
    │   ├── SpeechFacade_default.xex
    │   ├── XMediaFacade_default.xex
    │   ├── media/
    │   └── ...
    └── lsfg/                  (optional)
        └── Lossless.dll
```

**If the game is missing**, check for `/switch/pulse/game_root/default.xex`. An extra `game_root/game/` level will prevent startup. If your card already has a complete `/switch/game_root/`, you can leave it there. Avoid creating an empty `/switch/pulse/game_root/` because it takes priority.

**On first launch**, select **Pulse T110 RC2a TEST** in the homebrew menu. Wait for shader preparation and the intro videos. Pulse creates profile data and caches in `/switch/pulse/data/`. Leave LSFG off for the first drive. While parked, hold **L + R** and press **+**. The Pulse menu does not pause a race.

[Known limitations and feedback](testing.md). Keep your NRO, game code, assets, work volumes and full logs private.
