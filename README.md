<p align="center">
  <a href="https://pulse.mideco.dev/"><img src="https://pulse.mideco.dev/pulse-mideco.svg" width="360" alt="Pulse by MiDeCo"></a>
</p>

<p align="center">
  <strong>Independent homebrew for Nintendo Switch 2</strong><br>
  <a href="README.ru.md">По-русски</a> · <a href="https://pulse.mideco.dev/">Project site</a> · <a href="docs/testing.md">Test notes</a>
</p>

## What is Pulse?

Pulse is MiDeCo's homebrew project for running a locally built version of *Forza Horizon* (2012) on Nintendo Switch 2. The current work focuses on responsive steering, consistent frame times and a smoother first drive.

**We're preparing Pulse Builder for release.** We're testing T110 RC1 on Windows, macOS and Linux. This version requires compatible, pre-generated C++ sources and local graphics effect files. A game folder alone is insufficient. This repository currently contains the project overview and test results.

## What we are testing

- **First drive.** Pulse prepares known Vulkan pipelines before driving and remembers new ones as you play.
- **Handheld and docked play.** The renderer supports 720p and 1080p profiles. The active profile depends on the power source and your settings.
- **Controls.** Hold **L + R** and press **+** to open the Pulse menu. You can switch face-button layouts. The menu does not pause the game.
- **Optional features.** Boost can request higher clock speeds. Frame generation is off by default and requires a separately licensed component.

On one city route, the second T110 run had **4 frame intervals of 48 ms or longer**, down from **32** on the first drive. Both runs used battery power at 720p with frame generation off. The runs differed in length. [See the measured rates, setup and limitations](docs/testing.md).

## Testing and privacy

If you already have access to a test build, read the [testing checklist](docs/testing.md) before reporting an issue. Keep your game files, build output, saves, raw logs and third-party libraries private.

Pulse is an independent project. It is not affiliated with or endorsed by Microsoft, Xbox, Nintendo or the game's developers. Product names identify compatibility. No game content, executable builds or third-party libraries are distributed here.

[MiDeCo](https://github.com/mideco-tech) · [pulse.mideco.dev](https://pulse.mideco.dev/)
