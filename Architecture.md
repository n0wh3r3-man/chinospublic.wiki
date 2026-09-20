# Architecture

MVVM, with the layers kept apart by what each one is allowed to import.

```
Chinos/
  ChinosApp.swift            Builds the one live dependency container
  Model/                     Domain. No SwiftUI, no UIKit, no transport
    GameMode.swift           The two match formats; Rules constants
    Player.swift             One seat at the table
    ChinosGame.swift         The rules
    CPUStrategy.swift        Computer opponents
    GameMessage.swift        What devices say to each other
  Services/                  The outside world, each behind a protocol
    PeerTransport.swift      PeerID, PeerConnection, the transport protocol
    NearbySession.swift      MultipeerConnectivity implementation
    MotionMonitor.swift      CoreMotion implementation, plus an inert one
    HapticsService.swift     UIKit implementation, plus a silent one
    SettingsStore.swift      UserDefaults, or in-memory
    AppEnvironment.swift     The container, plus CPUPacing
  ViewModels/                Observable. No SwiftUI
    TablePresentation.swift  Display-ready shapes and semantic states
    GameViewModel.swift      The match
    MenuViewModel.swift      Front screen and the local/nearby choice
    LobbyViewModel.swift     Gathering nearby players
    SettingsViewModel.swift  Preferences, and How to play
    GameViewModel+Previews.swift  Posed tables for #Preview
    ViewModelIdentity.swift  Identity-only Hashable for navigation
  Views/                     SwiftUI only
    Theme.swift, MenuView.swift, StartMatchView.swift, LobbyView.swift,
    GameView.swift, HandView.swift, BetPickerView.swift,
    ResultOverlayView.swift, PlayersStrip.swift, SettingsView.swift,
    HelpView.swift
ChinosTests/
  ChinosGameTests.swift      The rules
  GameViewModelTests.swift   The view models
  TestDoubles.swift          Fake transport, recording haptics, manual motion
```

## The rules the layering actually enforces

These hold today and are worth keeping:

| Layer | May import | May not |
| --- | --- | --- |
| `Model/` | Foundation | SwiftUI, UIKit, MultipeerConnectivity, CoreMotion |
| `Services/` | whatever the platform needs | the view models |
| `ViewModels/` | Foundation, Observation, Model, Services | **SwiftUI** |
| `Views/` | SwiftUI, ViewModels | Model types, `MCPeerID`, `CMMotionManager` |

Worth checking after a change:

```bash
grep -rn "^import \(SwiftUI\|UIKit\)" Chinos/Model/      # expect nothing
grep -rn "^import SwiftUI" Chinos/ViewModels/            # expect nothing
grep -rn "ChinosGame" Chinos/Views/                      # expect nothing
```

The last one is the easiest to break by accident. `GameView` originally animated on
`model.game.phase`, which reached through the view model into the rules; it now
animates on `TablePhase`, a view-facing enum the view model derives.

## Model

`ChinosGame` is a `struct` holding the rules and nothing else. Everything it exposes
is either a pure query or a `mutating` move that applies or throws a `RuleError`.

```swift
mutating func hide(_ count: Int, for id: String) throws
mutating func placeBet(_ value: Int, for id: String) throws
mutating func startNextRound()
@discardableResult mutating func withdraw(_ id: String) -> Bool

func legalBets(for id: String) -> [Int]
func betError(_ value: Int, for id: String) -> RuleError?
```

`legalBets(for:)` is what the call picker is built from, so an illegal call is not
something the interface can produce. `betError(_:for:)` is the same check without
applying it, used on what arrives from a peer.

The original had its rules interleaved with XML parsing, push-channel registration
and `Dispatcher` callbacks in a single 1,412-line class, which is why it had no
tests. Pulling them out is most of the value of the port.

## Services

Every dependency on the platform sits behind a protocol with a real implementation
and a test double:

| Protocol | Live | Test / preview |
| --- | --- | --- |
| `PeerTransport` | `NearbySession` | `FakePeerTransport`, `OfflineTransport` |
| `MotionMonitor` | `AccelerometerMonitor` | `ManualMotionMonitor`, `InertMotionMonitor` |
| `HapticsService` | `SystemHaptics` | `RecordingHaptics`, `SilentHaptics` |
| `SettingsStore` | `UserDefaults` | `.inMemory()` |

`PeerTransport` deals in `PeerID`, an opaque token, rather than `MCPeerID`.
`NearbySession` keeps the mapping between the two internally, so
MultipeerConnectivity appears in exactly one file — which a grep confirms.

`AppEnvironment` collects the lot:

```swift
@MainActor
struct AppEnvironment {
    var settings: SettingsStore
    var haptics: HapticsService
    var pacing: CPUPacing
    var makeTransport: (String) -> PeerTransport
    var makeMotionMonitor: () -> MotionMonitor

    static func live(...) -> AppEnvironment     // the app
    static func preview(...) -> AppEnvironment  // inert
    static func testing(...) -> AppEnvironment  // doubles, no waiting
}
```

`CPUPacing` is how long the computer opponents appear to think. `.relaxed` in the
app, `.instant` in tests, which is why a test can play a whole match in milliseconds
without special-casing the delays away.

The container is passed explicitly — `ChinosApp` builds it and hands it to
`MenuView`, which builds the child view models from it. It is deliberately *not* in
the SwiftUI environment: `EnvironmentKey.defaultValue` is `nonisolated`, and a
`@MainActor` default cannot satisfy it under Swift 6 strict concurrency.

## ViewModels

`@MainActor @Observable` classes. Each exposes display-ready state and takes intents
as method calls. No SwiftUI, which is what makes them assertable.

Text arrives **already localised**, so a test can compare against
`String(localized: "result.win.continues")` and catch a wrong string as easily as a
wrong number. Styling arrives as semantic cases — `PlayerTile.State.calling`,
`.won`, `.left` — and `Theme` maps those onto colours and SF Symbols, which is the
one decision the view is better placed to make.

`GameViewModel` is the substantial one. It owns:

- the authoritative `ChinosGame` (or a mirror of the host's, as a guest);
- the CPU opponents, as a cancellable `Task` loop;
- peer sync (see [Multiplayer](Multiplayer));
- the flat-phone gesture, via an injected `MotionMonitor`;
- haptics.

Every move routes through the role:

```swift
switch role {
case .solo, .host: apply { try $0.placeBet(value, for: localPlayerID) }
case .guest:       transport?.broadcast(.bet(playerID: localPlayerID, value: value))
}
```

A guest never mutates its own copy of the rules. That one rule is what keeps two
devices from disagreeing about the table.

### What it hands the views

```swift
var phase: TablePhase
var promptText: String
var roundText: String
var closeFistTitle: String
var isChoosingHand: Bool
var isFistClosed: Bool
var isCallingNow: Bool
var coinsInHand: Set<Int>
var playerTiles: [PlayerTile]
var betOptions: [BetOption]
var betExplanation: String
var canConfirmCall: Bool
var reveal: RoundReveal?
var ruleComplaint: String?
var interruption: MatchInterruption?
```

### Intents

```swift
func toggleCoin(_ index: Int)
func closeFist()
func select(bet: Int)
func confirmCall()
func nextRound()
func dismissComplaint()
func beginSession()   // starts the flat-phone gesture, if enabled
func endSession()
func leave()
```

## Views

Thin. They lay out what the view model hands them and call intents. `GameView`
renders the phase it is given and presents the call picker and the reveal as
overlays; the original did the same with a stack of `Grid`s toggled between
`Visible` and `Collapsed`.

The two side effects that genuinely belong to the view layer stay there: the
navigation `dismiss`, and `UIApplication.isIdleTimerDisabled` for keeping the screen
awake during a match.

`Theme.Tile` is the flat Metro tile the original's menu was built from. It applies
padding *before* claiming width — the other order makes a tile wider than its
container and clips the text inside it, which is a real bug this port had and fixed.

## What the view-model tests caught

Worth recording, because it is the case for having them.

`GameViewModel` used to empty the player's in-progress pick whenever
`game.phase == .hiding`. That looks right and is wrong twice over:

- The phase stays `.hiding` from the moment *you* commit until *everyone* has, so
  closing your fist threw away the pick you had just made.
- A guest receiving the host's state at the start of a new round is back in
  `.hiding` with `isChoosingHand` true, so the stale pick from the previous round was
  *not* cleared.

Neither was visible on screen — the closed-fist artwork hides the coins either way —
which is exactly why it would have survived a play-through. The pick is now keyed on
the round number, cleared once when a new round is dealt, and three tests hold it
there.

## Previews

Every screen has at least one `#Preview`. Where a screen needs a match in a
particular state, `GameViewModel+Previews.swift` poses one by building a real
`ChinosGame` with fixed seats and making real moves:

```swift
static func previewCalling() -> GameViewModel {
    model { game in
        try game.hide(1, for: "cpu-1")
        try game.hide(2, for: "cpu-2")
        try game.hide(2, for: "me")
    }
}
```

Posing through the rules rather than assembling state by hand means a preview cannot
show a table the rules would never produce. The posing closure is `try!` on purpose:
a posed table that breaks the rules is a mistake in the preview, not something to
paper over.

The presentation types are plain values, so the smaller views take them directly and
their previews need no view model at all — see the `PlayersStrip`, `BetPickerView`
and `ResultOverlayView` previews.
