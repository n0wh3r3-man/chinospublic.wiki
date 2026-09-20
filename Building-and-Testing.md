# Building and Testing

## Requirements

- Xcode 16 or newer. Built and verified against **Xcode 27** with the **iOS 27 SDK**.
- iOS 17.0 deployment target.
- [XcodeGen](https://github.com/yonaskolb/XcodeGen) — `brew install xcodegen`.

## The project file is generated

`Chinos.xcodeproj` is produced from [`project.yml`](../blob/main/project.yml). Edit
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

33 Swift Testing cases, all against `ChinosGame` and `CPUStrategy` — no UI, no
network, no simulator interaction, so the whole suite runs in about 20 ms.

What they cover:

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

### One Swift Testing gotcha

`#expect` and `#require` wrap their expression in a closure, so a `mutating` call
cannot go inside one:

```swift
#expect(game.withdraw("p2"))            // error: '$0' is immutable
let stillViable = game.withdraw("p2")   // hoist it
#expect(stillViable)
```

## Concurrency

`SWIFT_STRICT_CONCURRENCY: complete` under Swift 6. A clean build produces no
warnings. If you touch `NearbySession`, keep the delegate callbacks hopping to the
main actor — see [[Multiplayer]].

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
