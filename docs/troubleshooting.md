# Troubleshooting

## I hear audio but the visualizer does not move

- In **ProjectMilkSyphon → Settings → Audio Source**, select BlackHole 2ch or the intended Loopback input, not the built-in microphone.
- Check the source volume. If macOS requires permission for this input, check **System Settings → Privacy & Security** for ProjectMilkSyphon. Permission names vary by macOS version. Only grant what the selected route needs, with the user's approval.

## The visualizer moves but I hear nothing

Check that the [Multi-Output Device](blackhole.md#creating-the-multi-output-device) is the selected output and includes your listening device. Selecting headphones alone may restore listening but bypass BlackHole.

## BlackHole 2ch does not show up

Follow the [missing-driver steps](blackhole.md#if-blackhole-is-missing) before reinstalling or interrupting audio.

## The visualizer input is too quiet or clips

Check the source level first. Raise gain for quiet input or lower it for clipping if the app exposes a gain control. Separate device volumes depend on the hardware and route.

## Bluetooth headphones are missing or out of sync

Connect them first, then add them alongside BlackHole if Audio MIDI Setup lists them. Bluetooth can add delay, so audio and visuals may not line up.

## ProjectMilkSyphon shows no presets

In **Settings → Files**, check that the app points to `~/share/projectM/` and the folder contains `.milk` files. If files are missing, see [preset setup](../SKILL.md#step-2-install-projectmilksyphon-and-presets).

## The app will not launch or macOS warns about it

Confirm you downloaded ProjectMilkSyphon from the vendor and that the warning is expected before considering an exception under current macOS instructions. If you cannot verify the source or explain the warning, stop. Don't disable security protections.

## Diagnostic script

From the repository root, run `./scripts/verify-audio-route.sh` to list inputs and outputs, look for BlackHole and a matching app process, and count local preset files. This does not prove route membership, audio signal, app responsiveness, or loaded presets.
