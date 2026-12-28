# Changelog

What changed in each version of Cross Clipboard, on every device. Phones update from [Google Play](https://play.google.com/store/apps/details?id=dev.chungxon.crossclipboard) and [the App Store](https://apps.apple.com/app/id6836214599), Windows from [the Microsoft Store](https://apps.microsoft.com/detail/9PB94DW7VZ9C), Mac, Linux and the Windows zip from [the latest release](https://github.com/chungxon/cross-clipboard-release/releases/latest).

## 1.1.6 (2026-12-28)

### New

- Formatted text between Mac and Windows: bold, links, lists and tables are kept, and pasted where the app takes them
- Quick picker (Mac and Windows): `Shift+Return` pastes plain text. Plain Text by Default (Settings, Desktop) makes that the default
- Paste as Text shortcut (Mac and Windows): pastes without formatting in any app. Set it in Settings, Desktop
- Edit a saved text from the history and send it as a new copy
- Skip Private Copies (Settings, Sync, off by default): a copy its app marked private, as password managers do, is not sent or saved
- Android: share up to 10 images to the app at once
- Your own Supabase: run the script again (Copy Script) to sync formatting

### Changed

- Home on a phone shows the first 3 pinned items, then Show All
- Notifications and widgets show "Private copy" instead of a copy marked private, such as a password. Copy still works

### Fixed

- Android: opening the app no longer replaces what you just copied with an older copy from another device
- Mac: opening a second copy of the app brings up the one already running

## 1.1.5 (2026-12-20)

### New

- Pins sync: a pinned text or image, its name and its folder reach your other devices
- Your pins come back after you sign in again, and on a new device
- Free syncs 5 pins, Pro 50. One past the limit stays pinned on that device only
- Pinned images stay on the server and count toward your image storage
- Your own Supabase: pins sync there too, with no limit. Run the script again first (Copy Script)

### Changed

- Copy something again and it moves to the top, listed once on every device
- Copying an item from the history moves it to the top on this device
- Sign Out says your synced pins come back when you sign in

### Fixed

- A device signed out from elsewhere keeps its history and pins until you sign in again

## 1.1.4 (2026-12-18)

### New

- Quick picker (Mac and Windows): a filter row under the search for Pinned, each pin folder, Text, Links or Images. `Ctrl+Tab` moves along it
- Quick picker: right click or `Cmd+K` (`Ctrl+K`) on a row to pin, move to a folder, rename or delete it, with Undo
- Quick picker: `Cmd+P` (`Ctrl+P`) pins a row, `Cmd+Y` (`Ctrl+Y`) previews its whole text or image, and a pinned item shows its name
- iPhone: Settings, Quick Access, Shortcuts explains the app's two Shortcuts actions
- A button takes you back to the top of a long history

### Changed

- Phones and narrow windows: a row of filters above the history (All, Pinned, folders, Text, Links, Images, More)
- iPhone: Copy Incoming Automatically says it works while the app is open

### Fixed

- The Pro page keeps each plan's badge at the end of its card

## 1.1.3 (2026-12-16)

### Changed

- Free sends 50 copies a day, texts and images together (was 500). Past it, copies stay on the device to send by hand. Pro and Self-Host keep 500
- Free opens the newest 100 items from the last 3 days (was 500 from 7 days). Older items are locked, not deleted, and pinned items stay open
- The quick picker, the keyboard, the bubble and the widgets follow the same limit

## 1.1.2 (2026-12-14)

### New

- Linux (beta): a `.deb` for Ubuntu and Debian, and a zip for other distributions. No quick picker and no notifications yet
- iPhone: Settings, About, Rate the App
- Connected Devices shows the browser extension as "Browser extension"

### Changed

- Self-Host has no device limit (was 10)
- Android: the update prompt waits until an update is 7 days old, and stays quiet for 7 days after a "No"

### Fixed

- Devices that lose live sync at the same moment reconnect a little apart, so they all get back in

## 1.1.1 (2026-12-11)

### New

- Self-Host, paid once: keep your synced copies and images in a Supabase project of your own (Settings, Sync, Server)
- What's New shows once after an update, and each item opens its screen
- Send Delay (Settings, Sync): text shared from another app waits 3, 5 or 10 seconds, with Undo
- Mac and Windows: the plan shows in Settings, Plan. Pro and Self-Host are bought on a phone and work on every device
- Mac and Windows: `Cmd+Shift+V` (`Ctrl+Shift+V`) can be the picker shortcut

### Fixed

- A pinned image stays on the device and opens offline
- Changing the password asks for a code sent by email, instead of signing out
- A device signed out from another one says so, and "Sign-in expired" reconnects on its own
- iPhone: signing in again syncs at once

## 1.1.0 (2026-12-04)

Android and iPhone only.

### New

- Pro, by the month or the year: no ads, up to 10 devices, more synced storage and all history on the device. One plan covers every device
- Settings, Plan shows your plan and what you use

### Changed

- Free: 2 devices, less synced storage, and the newest 500 items from the last 7 days open. Pinned items never lock
- Replace Old History and Replace Old Images are on by default: a full synced history drops its oldest copies instead of stopping

### Fixed

- After buying Pro, a device over the limit gets in at once
- Signing in again without closing the app syncs at once

## 1.0.9 (2026-12-02)

### New

- Android: a copy made in another app while you were away waits on Home ("Not sent yet") instead of going on its own
- Android: the Pinned Notification says whether copies send on their own
- Android: with the Clipboard Keyboard in use, copies send even after the app is swiped away (text only)
- Tap Version at the end of Settings, About to check for updates

### Changed

- Shorter, clearer text in every language

## 1.0.8 (2026-11-29)

### New

- Android: Pause and Resume on the Pinned Notification
- Android: while the Clipboard Keyboard is the default one, copies send in the background
- Android: pick the buttons of the Pinned Notification and the Floating Bubble. The bubble's list shows your copies beside it
- Share the App shows its link under the QR code
- Connected Devices: hold a device to select it, then remove several at once

## 1.0.7 (2026-11-28)

### New

- A new install shows three short pages before sign-in: a copy reaching your phone, how to send from this device, and that only your devices can read a copy
- After the PIN, a setup guide shows the steps left. Settings, About, Setup Guide opens it again

## 1.0.6 (2026-11-27)

### New

- Folders for pinned items, each with an icon, and a name for each pinned item. Search finds it by name
- Wi-Fi: a copied network shows its name, a QR code to join and Copy Password. New Wi-Fi in the compose sheet
- Phones: Scan Code in the compose sheet reads a QR code with the camera
- Send to some devices only, from the compose sheet
- A copy a password manager marks private stays private on your other devices
- Settings, Sync, Check Sync finds what stops sync, with a fix for each
- Contact Support offers a Feedback Form that needs no account, Email or GitHub
- Mac and Windows: `Cmd+V` (`Ctrl+V`) in the app sends the clipboard
- Android: Allow Background Use, so the Pinned Notification and the Floating Bubble come back after Android stops the app

### Changed

- Settings is a menu of sections
- The main screens fit at the largest text sizes

## 1.0.5 (2026-11-23)

### New

- Android and iPhone: Try It First opens the app with no account

### Changed

- Faster launch, and the PIN key is made about twice as fast
- The login screen says why an account is needed: it links your devices, and only they can read your copies

### Fixed

- Android: copies no longer show as `****` in Gboard and the Xiaomi keyboard
- Android (Xiaomi): Copy on a notification and Copy Automatically work with the app in the background

## 1.0.4 (2026-11-21)

### New

- iPhone: Check for Updates
- A new device shows how much of the history it has loaded, and loads it faster

### Changed

- Link a Device: Send Encryption Key is off by default. Turn it on for each device, or the new device asks for the PIN
- Delete Account confirms with a code sent by email, or with Apple
- The server keeps synced copies and images for 7 days (was 30)
- Phones: several shares in a row wait together, with one Undo

### Fixed

- Windows: copied images are sent again after the clipboard was out of reach for a moment

**Update every device:** linking this version with an older one asks for the PIN.

## 1.0.3 (2026-11-20)

### New

- iPhone: share an image from Photos or another app, sent without opening the app
- Mac: select text in any app, right-click, Services, Sync to Cross Clipboard
- iPhone: Copy in the notification of a copy from another device
- Settings, History, Link Previews, and Settings, Storage, Replace Old History
- Mac and Windows: Check for Updates opens the latest release

### Changed

- Contact Support opens the bug report form, with the version and the device filled in
- Only the app's own links act: other apps and web pages cannot make it copy or send

### Fixed

- Phones: an image copied on the phone is sent
- Android: an image copied in Samsung Gallery is sent as an image, not as text
- iPhone: sends from Share and the keyboard no longer wait for the app to open
- Windows: the picker paste no longer blocks the app, and Open at Login follows a moved app folder

## 1.0.2 (2026-11-17)

The first public beta, on Android, iPhone, Mac and Windows.

- Text and images reach your other devices, end-to-end encrypted with a key from your PIN
- A history with search, pins and details
- Mac and Windows: a menu bar or tray icon, and a picker that opens over any app with a shortcut
- Android: the share sheet, the text menu, Quick Settings tiles, widgets, the Floating Bubble, the Pinned Notification and the Clipboard Keyboard
- iPhone: widgets and Control Center controls
- Sign in with email, a code sent by email, Google or Apple, or scan a QR on a device already signed in
- 13 languages
