<p align="center">
  <a href="https://pulse.mideco.dev/"><img src="https://pulse.mideco.dev/pulse-mideco.svg" width="360" alt="Pulse by MiDeCo"></a>
</p>

<p align="center">
  <strong>Independent homebrew for Nintendo Switch 2</strong><br>
  <a href="README.ru.md">По-русски</a> · <a href="https://pulse.mideco.dev/#en">Project site</a> · <a href="docs/testing.md">Test notes</a>
</p>

## Pulse Builder T110 RC2a

**[Download the public test on GitHub](https://github.com/mideco-tech/pulse/releases/tag/t110-rc2a)** · [Build guide](docs/build.md) · [Report a problem](https://github.com/mideco-tech/pulse/issues/new/choose)

Pulse is MiDeCo's independent homebrew project for running *Forza Horizon* (2012) on Nintendo Switch 2. Pulse Builder runs on your computer and builds a personal application from your local files.

**Where do I get the C++ project?** When you build the PC version, the FH1-ReImagined 0.5.0 launcher generates these files from your own copy of the game. No programming is required. We tested RC2a with the base game without Title Update 4. Pulse uses the resulting project and the graphics effects from your game. You can also use an existing native T110 project. [How to prepare the project and choose the right folder](docs/build.md).

1. Open [the release](https://github.com/mideco-tech/pulse/releases/tag/t110-rc2a) and pick **`Pulse-Builder-T110-RC2a.zip`** under **Assets**. The automatic GitHub source archives contain this documentation. The named ZIP includes the builder source, Kit, instructions and licences.
2. [Verify the checksum and check your files](docs/build.md) with Python 3.11 or later. This check works offline without Docker.
3. After the check passes, use Git and local Docker with Buildx to build the application. Back up `/switch/pulse/` before testing it.
4. [Copy the files to your microSD card](docs/build.md#5-where-to-copy-files-on-switch-2). Copy `pulse-t110.nro` as `/switch/pulse-t110-rc2a.nro`. Copy the contents of your game folder, including `default.xex` and `media`, to `/switch/pulse/game_root/`. Keep `build-report.json` on your computer. You need KaiHEN to run the app.

**Test coverage.** We built RC2a from a compatible desktop project on Windows and checked startup and a short drive on Switch 2. Full builds on macOS and Linux remain experimental. [Test results and known limitations](docs/testing.md).

## On the console

- **First drive.** Pulse prepares known Vulkan pipelines before driving and remembers new ones as you play.
- **Handheld and docked play.** The renderer supports 720p and 1080p profiles. The active profile depends on the power source and your settings.
- **Controls.** Hold **L + R** and press **+** to open the Pulse menu. You can switch face-button layouts. The menu does not pause the game.
- **Optional features.** Boost can request higher clock speeds. Frame generation is off by default and requires a separately licensed component.

## Acknowledgements

Our thanks to Dyotson and the [FH1-ReImagined](https://github.com/FH1-ReImagined/ForzaHorizon1-ReImagined) contributors for sharing their source code and PC launcher. We adapted [their tools](https://github.com/FH1-ReImagined/ForzaHorizon1-ReImagined/tree/b074b1c59a0c667cbf158cf36735b1dbf9de8c5f/tools) to read graphics effects and prepare data for Vulkan. The builder archive lists our changes in `Kit/warm/SOURCE.md` and preserves the [original notice](https://github.com/FH1-ReImagined/ForzaHorizon1-ReImagined/blob/b074b1c59a0c667cbf158cf36735b1dbf9de8c5f/NOTICE.md) in `Kit/notices/FH1-ReImagined.md`.

## Feedback and licence

Report [build issues](https://github.com/mideco-tech/pulse/issues/new?template=builder.md) or [console issues](https://github.com/mideco-tech/pulse/issues/new?template=gameplay.md) in English or Russian. Include the version and steps to reproduce. Keep source inputs, game files, personal builds, saves, private libraries and full logs off the issue tracker.

The RC2a interface and Pulse Kit are distributed under **GNU GPL version 3**. See `LICENSE`, `TERMS.md` and `Kit/LICENSE.md` in the release for terms, third-party notices and attribution. The archive contains no game, translated game code, ready-to-run NRO or Lossless.dll. Only use material you have the right to use and adapt. The builder licence grants no rights to game assets, trademarks or distribution of your personal build.

MiDeCo develops Pulse independently. References to Microsoft, Nintendo and FH1-ReImagined do not imply their endorsement.

## Support Pulse

The public test is free. Optional donations help MiDeCo develop and test new releases.

<p>
  <a href="https://boosty.to/mideco/posts/fc3427b5-b667-4138-bb0a-478a6cd10f55"><img src="docs/support/boosty.svg" width="144" height="44" alt="Support on Boosty"></a>
  <a href="https://web.tribute.tg/d/XWS"><img src="docs/support/tribute-eur.svg" width="144" height="44" alt="Support on Tribute in EUR"></a>
  <a href="https://web.tribute.tg/d/XX6"><img src="docs/support/tribute-usd.svg" width="144" height="44" alt="Support on Tribute in USD"></a>
</p>

<details>
<summary><strong>Donate with crypto</strong></summary>

Use only the network shown for each asset. Check the address in your wallet before sending.

**Bitcoin (BTC)** · Network Bitcoin

```text
bc1qnqcc3vqmkc9jkev7suuypaphre35appau5gell
```

**Ethereum (ETH)** · Network Ethereum Mainnet

```text
0x05061Fc8Cf5A2Df093C49bf1c89E6716Bb974A9f
```

**Solana (SOL)** · Network Solana

```text
7925obZAL1uaXzzBT82qPYjBawaTD1UWR1isQYLkoH2B
```

**Tether (USDT)** · Network TRON (TRC-20)

```text
TSMK3dA9XGZ27HnmsFPvccEiuMVvhvAhjB
```

</details>
