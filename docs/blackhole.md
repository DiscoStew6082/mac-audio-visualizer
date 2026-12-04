# BlackHole setup

[BlackHole](https://github.com/ExistentialAudio/BlackHole) is a virtual audio driver. It makes audio sent to its output available as an input without screen recording.

## Installation

With Homebrew installed, run:

```bash
brew install blackhole-2ch
brew install switchaudio-osx
```

SwitchAudioSource is for the command-line checks and launcher.

### If BlackHole is missing

1. Look for **BlackHole 2ch** among both inputs and outputs in Audio MIDI Setup.
2. Check whether `/Library/Audio/Plug-Ins/HAL/BlackHole2ch.driver` exists. That shows the driver files are present, not that macOS has loaded them.
3. Follow current upstream recovery instructions before reinstalling or restarting. Restarting the Mac or the audio service interrupts audio; save work and get the user's approval first. Recheck the device lists afterward. Treat the restart suggestion in the diagnostic as optional, not a required first step.

## Creating the Multi-Output Device

1. Open **Audio MIDI Setup**.
2. Click **+**, then **Create Multi-Output Device**.
3. Check both your headphones, speakers, or audio interface (whichever you listen through) and **BlackHole 2ch**.
4. Right-click the new device and select **Use This Device For Sound Output**.

### Verify the route

`SwitchAudioSource -a -t output` lists available outputs, not which devices belong to the selected route. Check membership in Audio MIDI Setup and the selected output in **System Settings → Sound**. Then [verify playback and visuals](../SKILL.md#step-5-verify-playback-and-visuals).
