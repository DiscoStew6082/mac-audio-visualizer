---
name: mac-audio-visualizer
description: Set up a Winamp/MilkDrop-style audio visualizer on macOS using BlackHole + ProjectMilkSyphon. Routes browser/Twitch/stream audio to a real-time MilkDrop visualizer while preserving normal headphone output. Use when user wants music visualization, MilkDrop visuals, or audio-reactive graphics from stream audio.
---

# Mac audio visualizer setup

Send stream audio to BlackHole 2ch and your headphones or speakers at the same time. ProjectMilkSyphon reads BlackHole as an input; no screen recording is needed.

Ask before installing software, downloading assets, changing audio routes, granting permissions, or opening apps or streams on the user's behalf. A system-wide route can include audio from other apps; use per-app capture if you only want the browser.

## Step 1: Install BlackHole

Follow the [BlackHole guide](docs/blackhole.md#installation) to install BlackHole 2ch and SwitchAudioSource using [Homebrew](https://brew.sh).

## Step 2: Install ProjectMilkSyphon and presets

Check macOS compatibility on the [ProjectMilkSyphon download page](https://vdmx.vidvox.net/blog/projectmilksyphon) and install the app in `/Applications/`.

From the repository root, run:

```bash
./scripts/install-presets.sh
```

The script downloads third-party preset and texture archives to install under `~/share/projectM/`. In ProjectMilkSyphon, open **Settings → Files** and select that folder.

## Step 3: Route audio to both destinations

In Audio MIDI Setup, [create and select a Multi-Output Device](docs/blackhole.md#creating-the-multi-output-device) containing both your headphones or speakers and BlackHole 2ch.

## Step 4: Select the visualizer input

Open ProjectMilkSyphon. Under **Settings → Audio Source**, select **BlackHole 2ch**, not the built-in microphone.

## Step 5: Verify playback and visuals

```bash
./scripts/verify-audio-route.sh
```

The diagnostic reports device listings, a process match, and a local preset count. It doesn't verify the active route, signal, or loaded presets. If BlackHole is missing, follow the [driver recovery steps](docs/blackhole.md#if-blackhole-is-missing) before considering a restart.

Play a stream. Confirm you can hear it through your headphones or speakers and see the visualizer respond to the same audio.

### Quick launch for Twitch

```bash
bash scripts/launch_twitch_visualizer.sh your_channel_name
```

The launcher opens Twitch and opens ProjectMilkSyphon if it isn't running. You still need to select the input and check playback and visuals.

## Alternative: Loopback (paid)

[Loopback](docs/loopback.md) can limit capture to a single app instead of routing system audio.

## Troubleshooting

See [Troubleshooting](docs/troubleshooting.md) for audio, permissions, presets, and launch issues.
