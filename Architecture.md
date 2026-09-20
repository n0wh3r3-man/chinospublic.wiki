# Architecture

```
Chinos/
  ChinosApp.swift          App entry point
  Game/
    GameMode.swift         The two match formats; Rules constants
    Player.swift           One seat at the table
    ChinosGame.swift       The rules. Pure value type, no UI, no networking
    CPUStrategy.swift      Computer opponents
    GameSession.swift      Drives a match: rules + CPUs + peer sync
  Net/
    GameMessage.swift      What devices say to each other
    NearbySession.swift    MultipeerConnectivity transport
  Views/
    Theme.swift            Colours and the flat tile style
    MenuView.swift         Front screen and the local/nearby choice
    LobbyView.swift        Gathering nearby players
    GameView.swift         The table
    HandView.swift         Hand and coins
    BetPickerView.swift    Calling the total
    ResultOverlayView.swift  The reveal
    PlayersStrip.swift     The row of players
    SettingsView.swift     Preferences, and How to play
  Support/
    Settings.swift         Preferences, backed by UserDefaults
    Haptics.swift          Stand-in for the original's vibrations
  Resources/
    Localizable.xcstrings  English and Spanish
ChinosTests/
  ChinosGameTests.swift    Rules coverage
```

## The one important boundary

`ChinosGame` is a `struct` that holds the rules and nothing else. It does not know
about SwiftUI, MultipeerConnectivity, timers or the device. Everything it exposes is
either a pure query or a `mutating` move that either applies or throws a
`RuleError`.

That is what makes the rules testable without a simulator, a peer or a running app,
and it is why the test file can play whole matches in a loop. The original had its
rules interleaved with XML parsing, push-channel registration and `Dispatcher`
callbacks inside a single 1,412-line class, which is why it had no tests at all.

### Moves

```swift
mutating func hide(_ count: Int, for id: String) throws
mutating func placeBet(_ value: Int, for id: String) throws
mutating func startNextRound()
@discardableResult mutating func withdraw(_ id: String) -> Bool
```

### Queries the UI leans on

```swift
var phase: Phase              // .hiding, .betting, .roundResult, .matchOver
var activePlayers: [Player]
var bettingOrder: [Player]    // seat order, ties on id
var currentBettor: Player?
var takenBets: Set<Int>
var maxPossibleTotal: Int
var targetScore: Int
func legalBets(for id: String) -> [Int]
func betError(_ value: Int, for id: String) -> RuleError?
```

`legalBets(for:)` is what the call picker is built from, so an illegal call is not
something the interface can produce. `betError(_:for:)` is the same check without
applying it, used to validate what arrives from a peer.

## GameSession

`@MainActor @Observable`, one per match. It owns a `ChinosGame` and adds the three
things the rules deliberately do not cover:

- **CPU opponents.** A cancellable `Task` loop that plays every move currently due,
  with a pause between each so the table feels like people thinking.
- **Peer sync.** See [[Multiplayer]].
- **Feedback.** Haptics when your turn comes round and when a round resolves.

It has three roles — `.solo`, `.host`, `.guest` — and every move routes through
them:

```swift
switch role {
case .solo, .host: apply { try $0.placeBet(value, for: localPlayerID) }
case .guest:       nearby?.broadcast(.bet(playerID: localPlayerID, value: value))
}
```

A guest never mutates its own copy of the rules. That single rule is what keeps two
devices from disagreeing about the table.

## Views

Plain SwiftUI, no view models beyond `GameSession`. `GameView` renders the phase it
is handed and presents the call picker and the reveal as overlays; the original did
the same thing with a stack of `Grid`s toggled between `Visible` and `Collapsed`.

`Theme.Tile` is the flat, square-cornered Metro tile the original's menu was built
from. It applies padding *before* claiming width — the other order makes a tile
wider than its container and clips the text inside it.
