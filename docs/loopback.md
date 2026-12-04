# Loopback alternative (paid)

The [BlackHole guide](blackhole.md) uses a free driver and macOS Multi-Output Device. [Rogue Amoeba Loopback](https://rogueamoeba.com/loopback/) is a paid alternative when you want to capture one app, such as a browser. Check the vendor's current pricing, requirements, and setup instructions. Get approval before buying or installing on the user's behalf.

## Setup

1. Download from the vendor. Grant only the permissions needed for the chosen route, and only with the user's approval.
2. Create a virtual device in Loopback. For per-app capture, add the browser as the source and leave the system output on your usual listening device. Use system-wide routing only if you want to capture other apps and system sounds too. Follow the vendor's instructions for that broader route.
3. Make sure you can still hear the source. If the route needs a Loopback monitor, send it to your physical headphones or speakers. Exact controls depend on the version and configuration.
4. In **ProjectMilkSyphon → Settings → Audio Source**, select the Loopback virtual input carrying the chosen source, not the microphone. [Check that you can hear the source and see the visuals respond](../SKILL.md#step-5-verify-playback-and-visuals).
