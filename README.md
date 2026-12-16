# Frame24

Frame24 is an Android camera that can use a laptop display as a nearby light. Tap the shutter and FlashSync waits for the Windows receiver to display your chosen color before taking the photo. Continuous mode keeps the light on across shots or video clips.

**[Download Frame24 9.6 and the Windows receiver](https://github.com/PalaVikranth/Frame24/releases/tag/v9.6)**

## Quick start

1. Install **Frame24-9.6.apk** on Android 10 or later. This build can update the original 9.5 APK in place.
2. Extract **FlashSync-Windows.zip** on Windows. Run **Start.cmd** with Python 3 and Tkinter installed. Set the laptop brightness manually and point the display toward the subject.
3. Connect both devices to the same trusted Wi-Fi. Tap **FS** on the camera preview and enter the laptop IPv4 address and six-digit session PIN.
4. Select a color and intensity. Try **Test**, then choose **Flash** in Photo or **Continuous** in Photo or Video. Use the power icon beside FS to toggle continuous lighting.

For USB, run **USB.cmd** with ADB available, authorize the laptop and select USB in Frame24. See [the pairing guide](FlashSync.txt) for setup and troubleshooting.

## Camera controls

| Mode | Controls |
| --- | --- |
| Photo | JPEG, supported RAW capture, timer, framing guides, exposure and focus |
| Video | Zoom ramps, stabilization options and adjustable color looks |
| Pro Video | Manual exposure and focus where supported |
| Cinematic | On-device person segmentation and background blur |

Photos go to DCIM/Frame24 and videos to Movies/Frame24. Camera features depend on the device. A laptop screen works best at close range. The adjustable 100–1000 ms delay gives the camera time to meter the light. Actual timing varies with the display and network.

## Project files

- [Android source](Frame24-9.6-source.zip) contains the Android Studio project, Java tests, model and third-party notices. Extract it and open the Frame24 folder with JDK 17, Android SDK 35 and Gradle 8.9. The project uses Android Gradle Plugin 8.7.3. Use your own signing key and a distinct application ID for a side-by-side build.
- [Windows source](FlashSync-Windows.zip) includes the Python receiver, launchers and loopback tests. Run `python test_receiver.py` from the extracted FlashSync folder.
- [SHA-256 checksums](SHA256SUMS.txt) cover the APK and both ZIPs.

## Local network

The receiver listens on TCP 48241. It exchanges color commands, connection status and a session PIN in plaintext. Photos and videos stay on the phone. Use a trusted network, avoid port forwarding and close the receiver when finished.
