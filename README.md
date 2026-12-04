# mac-audio-visualizer

Use BlackHole and ProjectMilkSyphon to make Winamp/MilkDrop-style visuals from macOS audio. A Multi-Output Device sends audio to both BlackHole and your headphones or speakers, so you can keep listening without recording your screen.

## Setup

Follow [SKILL.md](SKILL.md) for setup and a listening test. See the [BlackHole guide](docs/blackhole.md) for routing details. Check the [ProjectMilkSyphon download page](https://vdmx.vidvox.net/blog/projectmilksyphon) for current macOS requirements. The launcher and diagnostic use [SwitchAudioSource](https://github.com/deweller/switchaudio-osx).

## Scripts

- [Preset installer](scripts/install-presets.sh): downloads projectM's [Cream of the Crop presets](https://github.com/projectM-visualizer/presets-cream-of-the-crop) and [MilkDrop texture pack](https://github.com/projectM-visualizer/presets-milkdrop-texture-pack). These downloads aren't bundled or pinned.
- [Audio diagnostic](scripts/verify-audio-route.sh): lists devices, checks for a matching visualizer process, and counts local preset files. It does not test audio playback.

## License

The README previously identified this repository as MIT, but the repository does not include a license text. Verify the license before reuse. Check the terms of third-party apps, presets, and textures separately.
