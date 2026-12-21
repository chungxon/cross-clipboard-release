# Cross Clipboard: install guide

Cross Clipboard sends what you copy to your other devices, end-to-end encrypted. It runs on Android ([Google Play](https://play.google.com/store/apps/details?id=dev.chungxon.crossclipboard)), iPhone and iPad ([App Store](https://apps.apple.com/app/id6836214599)), Windows ([Microsoft Store](https://apps.microsoft.com/detail/9PB94DW7VZ9C), or a download), macOS and Linux (a download from [the latest release](https://github.com/chungxon/cross-clipboard-release/releases/latest)), and in Edge and Firefox (an extension from [Edge Add-ons](https://microsoftedge.microsoft.com/addons/detail/cross-clipboard/blbccmggdbcgnihbmphefnpgjgdeiaeg) or [Firefox Add-ons](https://addons.mozilla.org/firefox/addon/cross-clipboard/)).

![A text, then a photo, copied on a Mac reach an iPhone, an Android phone and a Windows PC, then each feature plays in turn](https://github.com/chungxon/cross-clipboard-release/raw/main/media/demo.gif)

Bugs, ideas and questions: see [Feedback](#feedback). What changed in each version: [the changelog](CHANGELOG.md).

## Install on Android

Android 7 or later. Install [Cross Clipboard from Google Play](https://play.google.com/store/apps/details?id=dev.chungxon.crossclipboard).

## Install on iPhone or iPad

iOS 15 or later. Install [Cross Clipboard from the App Store](https://apps.apple.com/app/id6836214599).

## Install on macOS

macOS 12 or later.

1. Download `Cross-Clipboard-<version>-macos-universal.zip` from [the latest release](https://github.com/chungxon/cross-clipboard-release/releases/latest), for Apple silicon and Intel Macs. Unzip it and move `Cross Clipboard.app` to Applications
2. Open it. macOS asks whether to open an app downloaded from the internet: click Open. The app is notarized by Apple since `1.1.1`
3. Closing the window, or `Cmd+Q`, keeps the app running in the menu bar. Quit it from the menu bar icon's menu

To remove it, quit the app and move it to the Trash.

Or with [Homebrew](https://brew.sh): `brew install --cask chungxon/tap/cross-clipboard`, then `brew upgrade --cask cross-clipboard` for each update. If the app is already there from the zip, quit it and add `--force` to the install command: your history stays.

## Install on Windows

Windows 10 or 11, 64-bit.

Get [Cross Clipboard: Sync & Paste](https://apps.microsoft.com/detail/9PB94DW7VZ9C) from the Microsoft Store, then open it from Start. The Store updates it.

Without the Store (a PC with no Store, or a build before the Store has it):

1. Download `Cross-Clipboard-<version>-windows-x64.zip` from [the latest release](https://github.com/chungxon/cross-clipboard-release/releases/latest). Right-click it, Extract All, to a folder where it can stay, for example in Documents. Open at Login starts the app from there
2. Open `cross_clipboard.exe` in the extracted folder. The app is not signed, so Windows SmartScreen warns about it: click "More info", then "Run anyway"
3. Closing the window keeps the app running in the system tray (the up arrow next to the clock). Quit it from the tray icon's menu

To remove the Store app, right-click it in Start, Uninstall. To remove the zip, quit the app, delete the folder, and delete `%APPDATA%\dev.chungxon\Cross Clipboard`, where it keeps its history and key.

## Install on Linux

64-bit (x86_64), with a desktop as recent as Ubuntu 22.04 or Debian 12. New on Linux: tell us what does not work.

1. Ubuntu, Debian and others with apt: download `Cross-Clipboard-<version>-linux-amd64.deb` from [the latest release](https://github.com/chungxon/cross-clipboard-release/releases/latest) and install it with `sudo apt install ./Cross-Clipboard-<version>-linux-amd64.deb`. Open Cross Clipboard from the apps menu
2. Other distributions: extract `Cross-Clipboard-<version>-linux-x64.zip` to a folder where it can stay, install GTK 3 and libsecret if missing, and run `./cross_clipboard` there
3. The key is kept in the system keyring (GNOME Keyring, KDE Wallet). On KDE Plasma and Ubuntu's GNOME, closing the window keeps the app in the tray; on a desktop with no tray it quits the app

To remove it: `sudo apt remove cross-clipboard` (or delete the zip's folder), and delete `~/.local/share/dev.chungxon.crossclipboard`, where it keeps its history.

## Install in a browser

For a computer without the app. Add Cross Clipboard from [Edge Add-ons](https://microsoftedge.microsoft.com/addons/detail/cross-clipboard/blbccmggdbcgnihbmphefnpgjgdeiaeg) or [Firefox Add-ons](https://addons.mozilla.org/firefox/addon/cross-clipboard/). Chrome comes later. See [the guide](https://crossclipboard.chungxon.dev/docs/start/browser).

## First run

1. Create an account with your email and a password (at least 8 characters), or Continue with Google or Apple, or Email Me a Code. Apple can hide your email: the app still sends the code to the relay address Apple gives it
2. With email and password, open the link in the confirmation email, then sign in
3. Set a PIN of at least 6 characters. The PIN makes the key that encrypts your copies. The server never has it, so **a lost PIN cannot be recovered**: Forgot PIN resets it and the synced history is lost
4. On your other devices, sign in with the same account and PIN. Or choose Sign In with a Device on the new device (a computer shows a QR) and scan it from a phone already signed in: Settings, Connected Devices, Link a Device. On that phone, turn on Send Encryption Key to skip the PIN on the new device
5. On Android and iOS, allow notifications when asked, to get copies from other devices while the app is closed
6. The main screen shows First Steps: add a device, try a copy, then Quick Access on a phone or a picker shortcut on a computer

## What to try

- Copy a text or an image on one device, check it shows on the other
- Settings, Quick Access: Pinned Notification, Floating Bubble, Clipboard Keyboard, Share Without Opening
- The home screen widgets and the Send Clipboard Quick Settings tile
- Search, pins, details, deleting items, and Settings, Connected Devices
- Windows: set a Clipboard Picker Shortcut in Settings, Desktop (there is none by default). It opens your history over any app; pick an item and it is pasted there. A left click on the tray icon opens it too, an Alt-click opens the app window
- Windows: Open at Login and Show in Taskbar in Settings, Desktop
- iOS: Share a text or image to Cross Clipboard from another app, the Clipboard Keyboard and the widgets
- macOS: the Clipboard Picker Shortcut as on Windows. To paste into the app you were in, allow Accessibility when Settings asks (Paste into Other Apps); without it the item is only copied

## Known issues

- Android lets an app read the clipboard only while it is open. A copy made in another app is sent when you open Cross Clipboard, or right away through Share, the text menu, the tile, the Floating Bubble or the keyboard
- The Pinned Notification and the widgets get new copies while the app is closed only with Clipboard Notifications on (Settings, Notifications), and only texts. Images and long texts arrive when the app opens
- A notification for a copy shows its first 100 characters, a password too. To keep them off the lock screen, choose "Hide sensitive content" in the phone's lock screen notification settings
- Copies from password managers are sent like any other copy. One marked private stays private on your other devices, so most clipboard histories there skip it (Samsung Keyboard does not). A device on an older build does not get it: update every device
- A short or simple PIN is easier to guess for someone who gets the encrypted data from the server. Use a long one
- Do not tap ads to support the app: AdMob counts such taps as invalid and can turn the ads off

Windows:

- No notifications: copies from other devices show in the history and the picker, without a notification
- The picker cannot paste into an app run as administrator: the item is only copied, paste it with `Ctrl+V`
- A pick from a tray click is only copied, as the click takes the focus away from your app. Use the shortcut to paste
- After the picker closes, a text field in Cross Clipboard loses its cursor: click it again
- An image with transparency loses it
- With Open at Login, the window may flash for a moment when Windows starts

Linux:

- New, and tried only on test machines so far: a problem you see may be the first report
- Under Wayland the app sees the clipboard only while its window has focus: a copy made in another app is sent when you come back to Cross Clipboard, and only the latest one
- No clipboard picker, no shortcut and no notifications yet
- On GNOME without the AppIndicator extension there is no tray icon, so closing the window quits the app

iOS:

- iOS asks "Allow Paste" each time the app reads a copy made in another app, so copies are sent by hand by default. To stop the prompt, Settings, Sync, Paste Without Asking opens the app's page in iOS Settings: set Paste from Other Apps to Allow
- The Shortcuts actions ask you to unlock the iPhone first
- Share and the keyboard send right away only within about an hour of the app's last run. After that they say "Sends when you open Cross Clipboard": open the app once
- An account made with Continue with Apple: Delete Account confirms with Apple again. If you delete it another way, also remove the app in your Apple ID settings, under Sign in with Apple

macOS:

- Notifications only while the app runs (it stays in the menu bar). Copies sent while it is quit show in the history when it opens
- It does not update itself: download the new zip from Releases

The full list for each build is in the release notes on Google Play, the App Store and GitHub.

## Privacy

- Your copies and images are encrypted on the device with your PIN's key. The server stores them encrypted and cannot read them, and deletes them after 7 days
- The server sees your email, your account and device ids, device names, and when and how big each copy is
- Crash reports (Android, iOS): when the app crashes, a report with the error's type, where in the code it happened, the phone model and the system version goes to Firebase Crashlytics. It never holds your copies. Reports are deleted after 90 days
- Usage counts and timings (Android, iOS): which features are used (a sign-in method, a copy sent and whether it was text or an image, a second device, the first copy received, a setting changed) and how long some steps take go to Firebase, never what you copied. Turn it off in Settings, About, Share Usage Data
- Ads (Android, iOS): the app shows Google AdMob ads, a banner on the main screen and a few in the history list. AdMob gets the advertising ID, the IP address and the ads you see and tap, never your copies or your email
- Ad choices: on iOS the app asks whether apps may track you; without it the ads are not personalized. In the EEA and the UK it asks for consent; change it in Settings, About, Ad Privacy
- Windows, macOS and Linux send no crash reports, no usage counts and show no ads
- Pro (Android, iOS), by the month or the year: no ads, more devices and more synced history. The Mac, Windows and Linux apps show the plan; buy it on a phone
- Self-Host, paid once: your encrypted copies go to a Supabase project of your own, with no ads and no device limit. Buy it on a phone, set it up in Settings, Sync, Server
- Privacy policy: `https://crossclipboard.chungxon.dev/privacy`
- Delete your account and its data: Settings, Account & Security, Delete Account, or `https://crossclipboard.chungxon.dev/delete-account`

## Feedback

Copies not arriving? Settings, Sync, Check Sync shows what stops sync on this device, with a button to fix it.

[Open an issue](https://github.com/chungxon/cross-clipboard-release/issues/new/choose) (a GitHub account is needed), or email `lesonlhld@gmail.com`. In the app, Settings, About, Contact Support offers a feedback form (no account needed), an email or an issue, with the version, the device and the sync settings filled in, never what you copied. Issues are public. Include:

- what you did, what you expected, what happened
- the device model and its system version (Android, iOS, macOS), or the Windows version (run `winver`), or the Linux distribution and desktop (GNOME or KDE, X11 or Wayland)
- the app version (Settings, About)
- a screenshot or screen recording if you can

Never post or send your PIN, passwords or private copies.

Found a security problem? Report it privately, not in an issue: see [SECURITY.md](https://github.com/chungxon/cross-clipboard-release/blob/main/SECURITY.md).

## Updates

Google Play and the App Store update the app like any other. To get a fix sooner, open the app's page in the store and tap Update. The release notes say when an update matters, for example when an older version stops syncing.

To get an email for each new build, Watch [the release repo](https://github.com/chungxon/cross-clipboard-release) on GitHub: Custom, Releases.

The Microsoft Store app updates by itself. The zips and the `.deb` do not: download the new one from Releases. On macOS, quit the app and replace it in Applications. On Windows, quit the app from the tray, replace the folder's files and open it again. The history and the key stay, as they are kept in `%APPDATA%`. On Linux, install the new `.deb` with the same command, or replace the zip's files.

The desktop app (not the Store app) looks for a new build when it opens and once a day. Settings, About then shows the new version under Version: click it to open Releases.
