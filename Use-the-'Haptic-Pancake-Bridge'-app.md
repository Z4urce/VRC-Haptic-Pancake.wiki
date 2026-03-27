# 1. Download the app

1. Download the newest version on the [Releases](https://github.com/Z4urce/VRC-Haptic-Pancake/releases) page.
2. Save `hapticpancake_windows.exe` or `hapticpancake_linux` somewhere safe.
   * For auto-launching with VR to work (optional), SteamVR/etc needs the app to stay in one spot.

> [!WARNING]
> **Do not** store the app in a protected/admin folder, e.g. avoid `C:\Program Files`.  The app needs to save its own settings file.

# 2. Run the app

1. Run the downloaded Windows `.exe` or Linux bundled app.
2. If prompted, allow the app in your firewall.
   * The bridge app listens for incoming OSC/WebSocket messages and mDNS broadcasts (OSCQuery).

> [!NOTE]  
> You might get a false positive virus alert given how this app is built ([PyInstaller](https://pyinstaller.org)).  If you can't bypass that, download this repository and run `BridgeApp/main.py` using Python.

# 3. Setting up your trackers
⚠️ The app requires SteamVR running in the background to be able to communicate with the trackers.

**Match the trackers with the declared parameters. You can press the 'Test' button to send them a short vibration.**

![HPB](https://github.com/Z4urce/VRC-Haptic-Pancake/assets/32299536/3de0c068-720f-4ced-853c-b6a4ec3fe987)

* **Vibration Intensity**: Defines the pulse length sent to trackers in ms.
* **Vibration Pattern**: Introduces variety into the vibration and prevents drifting. You can chose from several proximity and velocity based patterns.
* **OSC Address**: Should be `/avatar/parameters` + the parameter you added to your avatar
* **Intensity Multiplier**: Allows you to set different vibration intensity to different trackers
* **Test button**: Sends a half second long pulse to the tracker

Everything should work now as intended. Enjoy!

# 4. Troubleshooting
* Does the Test button work?
  * No - Try increasing the multiplier. If nothing changes, the motor does not seem to be connected to the tracker. Check contacts once again.
  * Yes - If the Test button works, but you don't feel anything, try different patterns with different intensities. If this yields no result, check the OSC Listener's address and port. VRChat's default is `127.0.0.1` at `9001` so unless you are using an OSC Bridge, this should definitely work. The only thing that can be faulty after this is your avatar's parameters. Please double check them in the json file found in your AppData foler.