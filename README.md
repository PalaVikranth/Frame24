<div align="center">

# Frame24

**Turn your laptop screen into a light for your Android camera.**

[![Release 9.6](https://img.shields.io/badge/Frame24-v9.6-FFD60A?style=flat-square)](https://github.com/PalaVikranth/Frame24/releases/tag/v9.6)
![Android 10 and later](https://img.shields.io/badge/Android-10%2B-3DDC84?style=flat-square&logo=android)
![Camera2](https://img.shields.io/badge/Camera2-Manual_controls-64748B?style=flat-square)
![FlashSync](https://img.shields.io/badge/FlashSync-Wi--Fi_%2B_USB-2563EB?style=flat-square)

**[Download Android APK](https://github.com/PalaVikranth/Frame24/releases/download/v9.6/Frame24-9.6.apk)** &nbsp; · &nbsp; **[Download Windows receiver](https://github.com/PalaVikranth/Frame24/releases/download/v9.6/FlashSync-Windows.zip)** &nbsp; · &nbsp; [Release notes](https://github.com/PalaVikranth/Frame24/releases/tag/v9.6)

</div>

Frame24 combines manual camera controls, cinematic video and synchronized screen lighting. Use the camera on its own, or pair it with a Windows laptop for portraits, product shots and video.

## Screenshots

| Photo | Video | Pro Video | FlashSync |
|:---:|:---:|:---:|:---:|
| [![Photo mode with 13 MP selected and zoom controls](photo.jpg)](photo.jpg) | [![Video mode at 1080p and 30 fps with zoom dial](video.jpg)](video.jpg) | [![Pro Video with ISO, shutter speed, focus and grid lines](pro-video.jpg)](pro-video.jpg) | [![FlashSync with teal and orange split lighting, intensity and shutter delay](flashsync.png)](flashsync.png) |

Select a screenshot to view it at full size.

## FlashSync

| On the preview | What happens |
| --- | --- |
| **FS → Flash** | Tap the shutter in Photo. Frame24 waits for the laptop to display your chosen color, takes the shot and returns the screen to black. |
| **FS → Continuous** | Keep the same light across photos and clips. Tap the power button beside FS to switch it on or off. |
| **FS → Test** | Check the connection and preview a color without taking a picture. |

Choose daylight, soft white, vintage, warm, cool, split colors or a custom RGB value. Adjust intensity from 1% to 100%. For a first portrait, try **Soft white** with a **400 ms** shutter delay and position the laptop close to one side of the face.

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
