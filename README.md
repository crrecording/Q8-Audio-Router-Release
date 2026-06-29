# Q8-Audio-Router-Release
# Q8 Audio Router

**Q8 Audio Router** is a focused audio-routing control app for the PixelHue Q8.

It gives the audio person control over the parts of the Q8 that directly affect audio, without forcing them to dig through the full video/control workflow. The goal is simple: put the person responsible for audio decisions in charge of the audio routing decisions.

Current version: **0.1.0**

---

## What It Does

Q8 Audio Router provides a dedicated view for managing Q8 audio routing.

With it, you can:

* View Q8 audio inputs and outputs
* Change Q8 audio routing from a dedicated audio-focused interface
* Lock routing changes to prevent accidental edits
* Use fullscreen mode for a larger routing view
* Access the app locally from the standalone desktop app
* Use Dante subscription tools for Q8 Dante routing without needing to open Dante Controller

Q8 Audio Router is not trying to replace every Q8 control function. It is meant to give audio operators access to the controls they actually need.

---

## Download

Download the latest release from the GitHub Releases page.

Available builds:

```text id="uq9gzf"
Q8 Audio Router 0.1.0 macOS.zip
Q8 Audio Router 0.1.0 Windows.zip
```

Unzip the file for your operating system, then open the app.

On macOS:

```text id="6xg2ez"
Q8 Audio Router.app
```

On Windows:

```text id="fzzmji"
Q8 Audio Router.exe
```

The app is designed to run as a simple standalone desktop app. No compiling, dev server, or browser setup is required for normal use.

---

## Connecting to the Q8

Open the app, then manually enter the IP address of your Q8.

The Q8 and the computer running Q8 Audio Router should be on the same network.

Once connected, the app will load the available Q8 audio routing information and allow audio routes to be managed from the app.

---

## Dante Support

Q8 Audio Router includes Dante support for working with Q8 Dante channels.

The app can help with **Dante subscriptions** between the Q8 Dante channels and the devices they are being routed to, such as a mixer or other Dante receiver.

For supported Q8 Dante routing, this means you can make the needed Dante subscription directly inside Q8 Audio Router without opening Dante Controller.

The intended workflow is:

1. Find the Q8 Dante channel in the app.
2. Right-click the Q8 Dante channel.
3. Choose the appropriate Dante subscription destination.

The app should be able to auto-detect which Dante device is the Q8. If needed, there is also a manual selection option in the Dante settings window so the user can choose which discovered Dante device should be matched up with the Q8.

Dante control features require Dante control mode to be enabled in the app.

---

## Why This App Exists

In many setups, audio routing decisions belong with the audio operator.

Q8 Audio Router is built around that idea.

Instead of giving the audio person a full system-control surface full of unrelated video functions, this app focuses on the audio routing layer. It gives the audio person the control they need while keeping the workflow clear and direct.

---

## Release Notes — 0.1.0

Initial release for macOS and Windows.

Includes:

* Q8 audio routing view
* Manual Q8 IP address entry
* Audio-focused routing control
* Routing lock
* Fullscreen controls
* Standalone desktop app
* Early Dante device support
* Dante subscription workflow for Q8 Dante channels
* Automatic Q8 Dante device detection with manual selection available

---

## Status

This is an early release.

Testing and feedback are welcome, especially from users working with real Q8 audio routing and Dante workflows.

---

## License

License information has not been added yet.
