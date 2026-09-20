# Chinos

An iOS port of **Chinos** (English: *Spoof Game*), the Spanish bar game, originally
released for Windows Phone 8 in 2013.

Players hide nought to three coins in a fist, then call in turn what they think the
total on the table is. An exact call wins the round.

## Pages

| Page | What is in it |
| --- | --- |
| [[Rules]] | How the game is played, and both match formats |
| [[Architecture]] | How the code is laid out and why |
| [[Porting Notes]] | What the Windows Phone original did, and what replaced each piece |
| [[Multiplayer]] | The nearby-play protocol and its failure handling |
| [[Building and Testing]] | Generating the project, building, running, testing |
| [[Localisation]] | The bilingual string catalog and the locale-dependent artwork |
| [[Assets]] | Where each image came from and how it was prepared |

## At a glance

- **Language** Swift 6, strict concurrency `complete`
- **UI** SwiftUI, portrait only, dark only
- **Minimum** iOS 17.0
- **Bundle id** `eu.nowhereman.chinos`
- **Multiplayer** MultipeerConnectivity, host-authoritative, no server
- **Languages** English and Spanish
- **Tests** 33 Swift Testing cases over the rules engine

## Credits

Original game, artwork and wording by *no where man*
([nowhereman.eu](http://www.nowhereman.eu)).
