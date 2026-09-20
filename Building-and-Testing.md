# Building and Testing

## Requirements

- Xcode 16 or newer. Built and verified against **Xcode 27** with the **iOS 27 SDK**.
- iOS 17.0 deployment target.
- [XcodeGen](https://github.com/yonaskolb/XcodeGen) — `brew install xcodegen`.

## The project file is generated

`Chinos.xcodeproj` is produced from `project.yml`. Edit
the YAML and regenerate; do not hand-edit the project:

```bash
xcodegen generate
```

`project.yml` is where the bundle id, version, deployment target, Swift version,
`Info.plist` keys and the test target live.

One gotcha: XcodeGen writes literal `1.0` and `1` for `CFBundleShortVersionString`
and `CFBundleVersion` unless you set them explicitly, which leaves the About screen
showing the wrong version. They are pointed at `$(MARKETING_VERSION)` and
`$(CURRENT_PROJECT_VERSION)` so the version lives in one place.

## Build and run

```bash
./scripts/run.sh                 # booted simulator
./scripts/run.sh <device-udid>   # a specific one
```

The script builds, then **uninstalls and reinstalls** rather than installing over the
existing bundle. This matters: installing over an existing bundle can silently leave
the previous build running, so you sit there looking at a screen that does not
reflect the change you just made.

## Picking a destination

Simulator names repeat across runtimes, and `xcodebuild` refuses an ambiguous
destination. Use the UDID:

```bash
xcrun simctl list devices available | grep Booted
xcodebuild -project Chinos.xcodeproj -scheme Chinos \
  -destination 'id=<device-udid>' build
```

## Tests

```bash
xcodebuild -project Chinos.xcodeproj -scheme Chinos \
  -destination 'id=<device-udid>' test
```

Two Swift Testing suites. Neither touches the network, a real device or the UI, so
the whole thing runs in milliseconds.

### `ChinosGameTests` — the rules

| Area | Examples |
| --- | --- |
| Hiding | Betting starts only when every fist is shut; count must be 0...3; no hiding twice |
| Call order | Calls follow seat order; calling out of turn is rejected |
| Call validation | Not below your own hand; not above `3 × players`; no repeats; `legalBets` matches |
| Resolution | Exact call wins; no winner replays the round; reveals show every hand |
| Rounds | The table clears and the first caller rotates to the back |
| Tournament | The target formula matches the original's; the match ends on reaching it |
| Last lost | The round winner drops out; the table and maximum call shrink; the last player in loses |
| Walking away | Withdrawal unblocks either phase; a withdrawn hand stops counting; dropping below two players ends it |
| Wire format | A mid-round table survives encode/decode intact |
| CPUs | Only ever legal calls and legal hands; both formats always terminate |

### `GameViewModelTests` — the layer the views see

| Area | Examples |
| --- | --- |
| Choosing a hand | Tapping picks a coin up and puts it back; coins lock once the fist is shut; a coin index outside 0...2 is ignored |
| The gesture | Laying the phone flat closes the fist, once; nothing starts when the setting is off |
| Wording | Every prompt, winner line and verdict compared against the catalog string it should resolve to |
| Player tiles | Somebody else's call stays hidden until they make it; score shows only in a tournament; a player who won out reads as "left" and sorts to the end |
| Calling | Only legal calls are offered or selectable; a taken call is marked; confirming places it and clears the selection |
| The reveal | Nobody-won, you-won, somebody-else-won, and both match endings |
| Haptics | Your turn buzzes when the call reaches you |
| CPU opponents | They commit whether or not you have; a solo match plays through to a result |
| Hosting | The opening table is broadcast; a guest's move is applied and rebroadcast; an out-of-turn or too-small call is rejected to that guest alone |
| Being a guest | Intents go out instead of local mutation; the host's state is adopted; a rejection meant for somebody else is not shown |
| People leaving | A guest dropping mid-round does not stall the table; dropping below two players ends the match; leaving as host tells the guests |
| Menu and lobby | The opponent count is clamped and remembered; a lone device cannot start; a peer is seated under the name it announces; starting makes this device the host |

### Why they can exist at all

`AppEnvironment.testing()` hands the view model doubles instead of the platform:

| Double | Stands in for |
| --- | --- |
| `FakePeerTransport` | MultipeerConnectivity. Records what was sent and lets a test post messages and connect/drop peers by hand. |
| `RecordingHaptics` | The vibration motor. Counts what was asked for. |
| `ManualMotionMonitor` | The accelerometer. `layFlat()` fires the gesture. |
| `SettingsStore.inMemory()` | `UserDefaults`. Persists nothing. |
| `CPUPacing.instant` | The CPU thinking delays. No waiting. |
| `FixedGenerator` | `SystemRandomNumberGenerator`. Repeatable CPU choices. |

Because the view models resolve their own strings, a test can assert on wording:

```swift
#expect(reveal.verdictLine == String(localized: "result.win.continues"))
```

which catches a missing or mis-keyed catalog entry as readily as a wrong number.

### One Swift Testing gotcha

`#expect` and `#require` wrap their expression in a closure, so a `mutating` call
cannot go inside one:

```swift
#expect(game.withdraw("p2"))            // error: '$0' is immutable
let stillViable = game.withdraw("p2")   // hoist it
#expect(stillViable)
```

## Previews

Every screen has at least one `#Preview`. They run against
`AppEnvironment.preview()`, whose transport never finds anyone and whose motion
monitor never fires, so opening a preview does not start advertising on the network
or spin up the accelerometer.

Screens that need a match in a particular state get one from
`GameViewModel+Previews.swift`, which poses a real `ChinosGame` with fixed seats and
plays real moves into it. See [Architecture](Architecture).

## Concurrency

`SWIFT_STRICT_CONCURRENCY: complete` under Swift 6. A clean build produces no
warnings. If you touch `NearbySession`, keep the delegate callbacks hopping to the
main actor — see [Multiplayer](Multiplayer).

One thing to know: `EnvironmentKey.defaultValue` is `nonisolated`, so a `@MainActor`
type cannot be an environment value's default under Swift 6. That is why
`AppEnvironment` is passed explicitly from `ChinosApp` into `MenuView` rather than
living in the SwiftUI environment.

## If the simulator hangs

A test run that produces no output for minutes, with `simctl` processes sitting at
several minutes in `ps`, is a wedged simulator rather than a slow build:

```bash
pkill -9 xcodebuild
xcrun simctl shutdown <device-udid>
xcrun simctl boot <device-udid>
```

## Checking the Spanish build

Switch the simulator's language, which also swaps the artwork from coins to stones:

```bash
D=<device-udid>
xcrun simctl terminate $D eu.nowhereman.chinos
xcrun simctl spawn $D defaults write "Apple Global Domain" AppleLanguages -array es-ES
xcrun simctl spawn $D defaults write "Apple Global Domain" AppleLocale -string es_ES
xcrun simctl launch $D eu.nowhereman.chinos
```

## Signing

`project.yml` sets `CODE_SIGNING_ALLOWED: NO` so simulator builds need no team. Set
`DEVELOPMENT_TEAM` and drop that flag to build for a device — which you will need
anyway to test nearby play.
