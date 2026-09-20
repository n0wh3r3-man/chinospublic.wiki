# Multiplayer

Nearby play uses **MultipeerConnectivity**: same-room discovery and transport over
Wi-Fi and Bluetooth, with no server, no account and no internet. It replaces the
original's NFC pairing plus Microsoft Push Notification Service.

## Host-authoritative, not peer-to-peer

The original was genuinely peer-to-peer: every phone kept its own table and
re-derived the result from gossiped operations. One dropped message and two phones
disagreed for the rest of the match, with no way to reconcile.

Here **one device hosts**:

- The host owns the only authoritative `ChinosGame`.
- Guests send *intents* — "I am hiding two", "I call five" — and never mutate their
  own copy of the rules.
- After every change the host broadcasts the **whole table**.

A snapshot is a handful of players, so full sync is cheap and drift is impossible by
construction. The host also re-validates every guest intent through the same
`ChinosGame` checks the local UI uses, so a malformed or out-of-turn message is
rejected rather than trusted.

## Discovery

Service type `chinos-game`, declared in `Info.plist` as `_chinos-game._tcp` and
`_chinos-game._udp` under `NSBonjourServices`, with `NSLocalNetworkUsageDescription`
for the permission prompt.

Every device both advertises and browses. To stop two devices inviting each other at
once and flapping the session, only one side invites:

```swift
// Browser: invite only upwards.
guard peer.displayName > localPeerID.displayName else { return }
browser.invitePeer(peer, to: session, withContext: nil, timeout: 20)

// Advertiser: accept only downwards.
peer.displayName < localPeerID.displayName ? session : nil
```

On connecting, each device announces itself with `join(playerID:name:)` so the others
can seat it under the name from its settings rather than its device name.

Whoever taps **Start match** becomes the host: it stops advertising — so nobody can
join a table that has already dealt — and broadcasts the first state. Everyone who
receives that state becomes a guest.

## Messages

```swift
enum GameMessage: Codable, Sendable {
    case join(playerID: String, name: String)        // guest → host
    case state(ChinosGame)                           // host → everyone
    case hide(playerID: String, count: Int)          // guest → host
    case bet(playerID: String, value: Int)           // guest → host
    case nextRound(playerID: String)                 // guest → host
    case rejected(playerID: String, reason: RejectionReason)  // host → one guest
    case hostLeft                                    // host → everyone
}
```

JSON, sent `.reliable`. `RejectionReason` maps onto the original's error codes, so a
rejected move shows the same wording it always did — including *"Number too small —
are you a liar?"*.

## Where the transport stops

MultipeerConnectivity appears in exactly one file, `Services/NearbySession.swift`.
Everything above it talks to the `PeerTransport` protocol and addresses devices
through `PeerID`, an opaque token:

```swift
@MainActor
protocol PeerTransport: AnyObject {
    var peers: [PeerConnection] { get }
    var failureMessage: String? { get }
    var onMessage: ((GameMessage, PeerID) -> Void)? { get set }
    var onPeersChanged: (([PeerConnection]) -> Void)? { get set }
    func start()
    func stopDiscovery()
    func stop()
    func broadcast(_ message: GameMessage)
    func send(_ message: GameMessage, to peers: [PeerID])
}
```

`NearbySession` keeps the `PeerID ↔ MCPeerID` mapping internally, assigning a fresh
token per connection. Two players using the same alias therefore stay distinct,
which addressing by `displayName` would not have managed.

This is what makes the whole nearby path testable without two phones:
`FakePeerTransport` records what was sent and lets a test connect peers, drop them
and post messages back by hand. See [Building and Testing](Building-and-Testing).

## Concurrency

MultipeerConnectivity calls its delegates on a private queue, and the project builds
under Swift 6 strict concurrency `complete`. `NearbySession` is `@MainActor`; its
delegate is a separate nested class whose every callback hops to the main actor
before touching it.

`MCPeerID`, `MCSession` and the invitation handler are immutable or single-use in
practice but are not declared `Sendable`, so each crosses the hop in a small
`@unchecked Sendable` box. These boxes are the only unchecked concurrency in the
project.

## When people leave

| What happens | Result |
| --- | --- |
| A guest drops mid-round | The host marks them withdrawn. Anything they already committed stands; their missing hand or call no longer holds up the round, which resolves on the calls actually made. |
| Enough guests drop that fewer than two players remain | The match ends and everyone is told the table was abandoned. |
| The host leaves | The host broadcasts `hostLeft`; guests are told the match is over. A guest that loses every peer assumes the same. |

`ChinosGame.withdraw(_:)` does the rules half of this: it deactivates the player and,
if that unblocks the current phase, advances it. It returns `false` when too few
players are left to carry on. Five tests cover it.

## Testing it

MultipeerConnectivity does not discover peers between Simulator instances, so nearby
play needs **two or more physical devices** on the same Wi-Fi network, or with
Bluetooth on.

What *can* be checked without them, and is:

- The lobby starts advertising and browsing. The log shows `Start advertising peer …
  type [_chinos-game._tcp]`, `Server did publish` and `Ignoring self for now`.
- The wire format round-trips. `stateSurvivesEncodingForPeers` encodes a mid-round
  table, decodes it, and asserts the result is identical and still knows whose call
  is next.
- The whole host and guest protocol, against `FakePeerTransport`: the opening
  broadcast, a guest's move being applied and rebroadcast, out-of-turn and too-small
  calls being rejected to that guest alone, a guest adopting the host's state,
  rejections meant for somebody else being ignored, peers dropping mid-round, and
  the table being abandoned.

What still needs two devices is discovery itself — the invitation handshake and the
Bonjour browse — and the real `MCSession` transport under it.
