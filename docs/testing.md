# Testing Pulse T110

[Project](../README.md) · [По-русски](testing.ru.md)

## Public test · T110 RC2a

[Get the release](https://github.com/mideco-tech/pulse/releases/tag/t110-rc2a) · [Build guide](build.md)

**What changed.** RC2a fixes a shared memory addressing error in builds from an existing desktop C++ project. In RC2 the monitor could keep updating over a black screen after the loading animation. In the RC2a console check the intro videos played and driving started.

**What we tested.** The desktop project built on Windows using a previously installed toolchain. On Switch 2, the build identified itself as **Pulse T110 RC2a TEST** (`0.1.0-rc2a.110`). With an existing cache, battery power, Boost Max, 720p and frame generation off, the measured section covered 1,080 frames in 36.11 seconds, averaging 29.91 FPS. One interval exceeded 48 ms. This short run did not cover the full city route, the map at 1080p or long sessions.

**Known limitations**

- Full RC2a builds on macOS and Linux still need confirmation. The desktop interface uses Russian labels. The console menu supports 11 languages.
- New graphics pipelines can still cause occasional pauses. The first drive and a repeat drive may differ.
- After an abnormal exit, if settings cannot be written, the menu may stay open even when you press B. Check free space and write access before testing.
- RC2a shares its profile with T110. Back up `/switch/pulse/` with the app closed.

## Earlier internal T110 · Two drives through the city

Both runs used the same Nintendo Switch 2, the same player profile, battery power, 720p, Boost Auto and Vulkan. Frame generation was off. The first run started without an existing pipeline cache. The second used the cache accumulated during the test, including a short launch that ended before driving.

| Measurement | First drive | Repeat drive |
|---|---:|---:|
| Time driving | 205.35 s | 187.37 s |
| Frames in complete measurement windows | 6,060 | 5,580 |
| Average frame rate | 29.57 FPS | 29.80 FPS |
| Long intervals (at least 48 ms) per 1,000 frames | 5.28 | 0.72 |
| Intervals of at least 100 ms | 10 | 0 |
| Pipelines ready at startup | 591 | 840 |
| Pipelines created while driving | 70 | 1 |
| Time spent waiting for pipeline creation while driving | 1,720 ms | 23 ms |
| Median time from input poll to presentation call | 67.5 ms | 51.6 ms |

These are two measurements on one route using an internal build. The last row excludes display latency. Traffic, route timing and cache contents vary. This earlier comparison is separate from the RC2a startup test.

## Reporting a problem

[Build issue](https://github.com/mideco-tech/pulse/issues/new?template=builder.md) · [Console issue](https://github.com/mideco-tech/pulse/issues/new?template=gameplay.md)

1. Back up your profile before changing builds. Keep your regular save separate from any test profile.
2. Write down the build, power source, resolution, Boost and frame generation settings. Record whether this was a first or repeat drive.
3. For map issues, try the same action at 720p and 1080p while stopped. Describe whether the full map or the small car marker changed.
4. For a hitch, report the approximate time, road or landmark and whether it happens again on the same route.
5. For a build issue, include the host operating system, Python version, failing stage and a short, redacted error message.

Do not upload files from the game, save data, caches, personal builds, memory dumps, private libraries or full logs. Remove usernames, local paths and session IDs. You can describe a problem in English or Russian.
