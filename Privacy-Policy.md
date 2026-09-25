# Privacy Policy

**Coin Bluff** (*Chinos* in Spanish) collects nothing about you, on iPhone, iPad or Android.

Last updated: 25 September 2026.

## The short version

There is no account, no sign-in, no analytics, no advertising, no tracking and no server. The app never sends anything to us, because there is nothing for it to send anything to. The exceptions on Android are two parts of Google Play services, the QR scanner and Nearby Connections, described under Third parties.

## What stays on your device

- The player name you choose, and your settings: gestures, vibration, sound, "help me call", how long a call stays on screen, whether calls are read out, and how many computer opponents you last played.
- **Results**: the matches and World Cups you finish, with the names the other players at the table chose. You can clear them in the app at any time.
- **World Cup tickets**: while you are in a cup, which cup it is, the code it was entered with, and the secret its organiser gave your phone, so it can be called back to its matches. A ticket is thrown away when the cup ends or you leave it.

Nothing here leaves your device except as described below, and deleting the app removes all of it.

## What is exchanged when you play with people nearby

Phones talk to each other directly, with no server in between:

- **iPhone and iPad** use Apple's MultipeerConnectivity, over Wi-Fi and Bluetooth.
- **Android** phones play with iPhones and iPads over the local Wi-Fi network: the table is found with Bonjour (DNS-SD) and joined with a direct connection.
- **Android** phones play with each other over Google's Nearby Connections, which uses Bluetooth, Bluetooth Low Energy and Wi-Fi Direct between the phones, with no network needed.

During a match or a cup the phones at the table exchange player names, the state of the game (hands once opened, calls, scores) and, in a cup, the bracket. A cup's organiser sends each entrant's phone a secret, to it alone, which that phone offers to be let back in.

Every connection is encrypted. Multipeer sessions are required to be encrypted; local-network connections agree a key between the two phones (P-256) and encrypt everything after it (AES-256-GCM); Nearby Connections encrypts every connection itself. A private table's code and a cup's code are never advertised: they travel inside the encrypted request to join, and are checked by the phone being asked.

## Permissions

- **iPhone and iPad**: local network and Bluetooth, to find the people at your table; motion, to close your fist when you lay the phone flat; the camera, only while you scan a World Cup's QR code, with nothing recorded or kept.
- **Android**: network access and Wi-Fi multicast, used only on your local network to find and join tables; "nearby devices" (Bluetooth and nearby Wi-Fi), to find other Android phones and open tables for them; vibration. On Android 12 and older, and on phones whose Google Play services is out of date, Android also asks for location before an app may look for Bluetooth devices: the app asks for it only when Nearby Connections says it needs it, and never reads where your phone is. There is no camera permission: scanning a World Cup's QR code uses Google Play services' code scanner, which reads the code on your phone and hands the app only its text. Laying the phone flat uses the motion sensor, which needs no permission.

Reading calls out loud, when you turn it on, uses your device's own speech engine.

## Third parties

There are no advertising, analytics or crash-reporting services in either app, and on iPhone and iPad no third-party code at all.

On Android, two parts of Google Play services are used:

- **The QR scanner** runs only when you tap Scan; typing the code instead never starts it. Google reads the code on your phone, and states that its scanner may send Google basic diagnostic information — the device model and system version, the app's name and version, how long a scan took and any error codes — encrypted, and not passed on to anybody else.
- **Nearby Connections** runs while you look for a table, or open one, for other Android phones. Google states that it collects usage analytics to improve it: how quickly and reliably phones find and connect to each other, with the device model, country, system version and the app's package name. You can turn this off in your phone's Settings, under Google › Usage & diagnostics.

Neither sends anything about you, your games or the people you play with. Google's own terms and privacy policy apply to them.

## Children

The app is a hand-game pastime with no chat, no user-generated content beyond a player name, no purchases and no data collection.

## Changes

If this policy ever changes, the updated version will appear on this page with a new date above.

## Contact

Questions about privacy: info@nowhereman.eu. See [Support](Support).
