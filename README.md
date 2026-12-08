# Knock 1.0

Open your favorite Mac app with two light taps on the body of your MacBook. Tap to either side of the trackpad. Knock reads the built-in accelerometer and brings your chosen app to the front, launching it if needed.

## Install from the disk image

1. Open **Knock-1.0.dmg** in Finder.
2. Drag **Knock.app** onto the **Applications** shortcut in the disk image. If an older copy is running, choose **Quit Knock** from its menu before replacing it.
3. Eject the **Knock 1.0** disk image and open **Knock** from Applications.

## Quick start

1. Open **Knock.app**. If you have the source ZIP, follow **Build from source** below first.
2. Click the **fist icon** in the macOS menu bar. Look for **Listening for a double-knock**.
3. Click **Choose Application…**, select a macOS application and click **Choose**. For example, choose Notes, Safari, Terminal or ChatGPT. Use **⌘⇧G** in the picker to go directly to a folder such as `/System/Applications` or `~/Applications`. You can also choose an app on a mounted external drive.
4. Click **Open [app name]** to confirm the target. Switch to another window, wait about a second after typing or clicking, then lightly tap the case twice with a fingertip. A quarter-second between taps is a good starting point.

Before you choose an app, Knock looks for the Codex desktop app, which can appear in Finder as **ChatGPT**. You can pick another app even if Codex is absent. Both sides trigger the same selection. The target and sensitivity are saved for your macOS user account.

## Compatibility

- Apple silicon MacBook with a compatible Apple SPU accelerometer. The build targets **macOS 13 or later**. Live sensor input was verified on a MacBook identified as **Mac17,2** running **macOS 26.6.2**.
- Hardware support depends on the accelerometer interface exposed by macOS. An Apple silicon chip by itself does not guarantee support. Knock checks the sensor at launch and displays its status in the menu.
- The target can be any installed macOS application bundle (`.app`) that macOS allows you to launch. For a shell script or a Shortcut, first export or wrap it as a launchable macOS app and select that bundle.

## Menu and settings

| Menu item | Purpose |
| --- | --- |
| Listening for a double-knock | The sensor is sending live data. The next line shows the time of the last recognized double-knock or a launch message. |
| Open [app name] | Open or activate the selected app immediately. Works while listening is paused. |
| Choose Application… | Pick a new target. Cancel keeps the current selection. |
| Sensitivity → Low / Medium / High | Medium is the default. Choose High for lighter taps or Low if ordinary vibrations trigger the app. |
| Launch at Login | Start Knock when you sign in, including after a restart. Click again to turn it off. |
| Pause Listening / Resume Listening | Release the sensor, or start listening again. Opening Knock after quitting starts a new listening session. |
| Quit Knock | Close the menu-bar utility. Reopen Knock.app to listen again. |

### Launch automatically after a restart

1. Keep Knock.app in a permanent location such as **Applications** and run that copy.
2. Click the fist icon and select **Launch at Login**. A checkmark means macOS has enabled it for your account.
3. To turn it off, click **Launch at Login** again. Knock keeps running for the current session.
4. If the item shows a dash, registration is waiting for approval. Select **Approve in System Settings…** and allow Knock in Login Items, or click the dashed toggle to cancel the registration.

Knock starts after you sign in. The selected target app opens on the next double-knock. The toggle reads its state from macOS each time the menu opens, including changes you make in System Settings. [Apple Service Management documentation](https://developer.apple.com/documentation/servicemanagement/smappservice)

## How taps are recognized

Knock reads acceleration along three axes. It tracks the background acceleration, then looks for two short changes that settle between taps. The second tap must begin **125–530 milliseconds** after the first. After a match, the detector waits **1.2 seconds** before it accepts another gesture. Recent keyboard presses and mouse clicks suppress activation for about **0.65 seconds**.

The sensor measures vibration across the laptop body. A bump to the desk can travel into the case. Stable placement and a lower sensitivity can help. Knock automatically reconnects the sensor after sleep and retries if the data stream stops.

## Build from source

On a compatible Mac, install the **Xcode Command Line Tools** if needed:

```sh
xcode-select --install
```

Unzip the source archive, open Terminal in the extracted folder containing `build.sh`, then run:

```sh
./build.sh
open build/Knock.app
```

The script compiles the Objective-C and C sources, builds the icon resources, and signs the app locally with an ad-hoc signature. It uses Apple frameworks and command-line tools included with macOS or the Xcode Command Line Tools. You can copy the resulting app from `build/` into Applications. Quit any earlier copy of Knock before opening the new one.

**Run the tests**

```sh
./test.sh
```

The tests cover simulated taps along each axis, rejected single taps and out-of-window pairs, the cooldown, selecting different application bundles, reloading the saved selection and handling a missing target. They use a temporary preferences domain.

**Check the actual launch target**

```sh
./build/Knock.app/Contents/MacOS/Knock --check-launch
```

This opens the configured app through the same macOS launch code used by the gesture. It prints the foreground app identifier on completion or reports a launch error.

## Troubleshooting

| What you see | What to try |
| --- | --- |
| No window after opening Knock | Look for the fist in the menu bar. Knock runs there and has no main window or Dock icon. |
| Accelerometer not found | This Mac does not expose the expected sensor. Confirm you are running Knock on the MacBook whose case you are tapping. |
| Waiting for sensor data… | Wait a few seconds. If the message persists after wake, use Pause Listening and Resume Listening or reopen Knock. |
| Could not open accelerometer | Quit any other copy of Knock or motion utility and reopen Knock. The status includes the system error code. |
| The app opens from the menu but misses taps | Put the MacBook on a steady surface, wait a second after typing or clicking, switch to High and try two light taps about a quarter-second apart. |
| The app opens unexpectedly | Switch to Low or pause listening while moving the laptop. |
| The selected app is unavailable | Reconnect its drive or reinstall it, then use Choose Application… to point Knock to the copy you want. |
| macOS blocks a downloaded binary | Build locally with the steps above. This project uses local ad-hoc signing and does not include Apple notarization. |

## Privacy and removal

Motion samples are processed in memory. Knock uses elapsed time since key and mouse events to reduce accidental launches. It does not record keystrokes, use the microphone, or send sensor data over the network. The selected application's location and sensitivity are stored locally in macOS preferences.

To uninstall, turn off **Launch at Login**, choose **Quit Knock**, and move Knock.app to the Trash. To clear its saved settings as well, run this after quitting:

```sh
defaults delete local.knockcodex.app
```

## Repository contents

| Path | Contents |
| --- | --- |
| `App.m` | English menu, status icon, sensitivity and sensor lifecycle |
| `Target.h`, `Target.m` | App selection, saved bookmark and launch via NSWorkspace |
| `Motion.h`, `Motion.m` | IOKit accelerometer connection and report decoding |
| `Gesture.h`, `Gesture.c` | Double-knock detection |
| `Assets/` | App icon and menu-bar artwork |
| `Tests/`, `test.sh` | Regression tests and test runner |
| `Info.plist`, `build.sh` | Version, bundle metadata and local build |

The source archive is ready to extract into a Git repository. The generated `build/` folder is ignored. The companion disk image contains the ready-to-install app.
