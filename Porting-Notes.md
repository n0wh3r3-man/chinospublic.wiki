# Porting Notes

The original was a Windows Phone 8 Silverlight app: C# and XAML, about 3,600 lines
across five pages, built in Visual Studio with the Windows Phone Toolkit, AdRotator,
Inneractive ads and RateMyApp.

This page records what each piece of it became.

## Platform mapping

| Windows Phone 8 | iOS |
| --- | --- |
| Silverlight + XAML | SwiftUI |
| `PhoneApplicationPage` navigation with query strings | `NavigationStack` with typed routes |
| `ApplicationBar` buttons | Inline buttons and a toolbar item |
| `Popup` for the walkthrough | A `How to play` screen |
| `Panorama` settings page | `Form` |
| `LoopingSelector` digit wheels | A grid of the calls that are actually legal |
| `Storyboard` / `DoubleAnimation` | SwiftUI `.animation(_:value:)` |
| `VibrateController` with millisecond durations | `UIImpactFeedbackGenerator` / `UINotificationFeedbackGenerator` |
| `Microsoft.Devices.Sensors.Accelerometer` | `CoreMotion` `CMMotionManager` |
| `.resx` resource files | `Localizable.xcstrings` string catalog |
| `IsolatedStorageSettings` | `UserDefaults` |
| `PhoneApplicationService.UserIdleDetectionMode` | `UIApplication.isIdleTimerDisabled` |
| NFC `ProximityDevice` pairing | MultipeerConnectivity discovery |
| Microsoft Push Notification Service | MultipeerConnectivity sessions |
| `EmailComposeTask` sharing a `xinos://` link | Not needed — discovery is automatic |

## Multiplayer: the substantial rewrite

This is the only part that could not be translated, because it rested on two things
iOS has no equivalent for.

**The original.** Two phones were held back to back; NFC handed over a push-channel
URL; from then on every phone kept its own copy of the table and gossiped
`WANT_TO_PLAY`, `RANDOM`, `BET`, `RESULT`, `REPEAT` and `LEAVE` operations as XML
over push notifications, each device re-deriving the result independently. Players
without NFC were emailed a `xinos://mode=…&url=[…]` link.

That design is fragile in a way the code shows: a dropped message left one phone's
table permanently out of step with the others, and there was no way back.

**The port.** MultipeerConnectivity covers the same ground — same-room discovery
over Wi-Fi and Bluetooth, no server, no account, no internet — and one device hosts.
See [Multiplayer](Multiplayer) for the protocol. The short version: guests send intents, the
host owns the only authoritative `ChinosGame` and broadcasts the whole table after
every change. A state snapshot is a handful of players, so full sync costs nothing
and the table cannot drift.

## Things dropped

| Dropped | Why |
| --- | --- |
| Inneractive interstitials, AdRotator banners | Both SDKs are long dead. No ads in the port. |
| "Remove Banners!" purchase | Nothing to remove. |
| RateMyApp feedback overlay | Superseded by `SKStoreReviewController` if it is ever wanted. |
| `LittleWatson` crash mailer | Superseded by the platform's own crash reporting. |
| Push notification toggle | There is no push. |
| 40-odd `AppResLib.dll.*.mui` files | These localised only the Windows Phone tile name. |

## Things added

| Added | Why |
| --- | --- |
| Single-device play against CPU opponents | The original needed two phones to do anything at all. This makes the game playable alone, and testable in the Simulator, where MultipeerConnectivity cannot find peers. |
| A rules engine with tests | See [Architecture](Architecture). |
| Hidden-count and call-range validation | Two checks the original meant to make but did not. See [Rules](Rules). |
| Walk-away handling | A player who drops no longer leaves the round waiting on a hand that is never coming. |

## Faithful details worth keeping

- The accent is `#A4C400`, the Windows Phone "Lime" the game shipped with, sampled
  from the 2013 store screenshots.
- The coin, stone and hand artwork is the original's. See [Assets](Assets).
- Tapping a coin moves it into the palm and tapping it again takes it back out,
  because `stone_Tap` ran its storyboard in both directions.
- Laying the phone flat closes your fist. The original watched for accelerometer
  Z within 0.25 of 1.0; iOS reports −1 where Windows Phone reported +1, so the port
  tests `abs(abs(z) - 1.0) <= 0.25`.
- Leaving a match asks first, as the original did when you pressed Back.
- The screen is kept awake during a match.
- Seat rotation after each round, so calling first moves around the table.
- The Spanish and English wording is the original's, error messages included.
- Portrait only, as the original declared `SupportedOrientations="Portrait"`.

## Version

The original reached 1.4.8.0. The port starts a fresh iOS line at **2.0 (1)**.
