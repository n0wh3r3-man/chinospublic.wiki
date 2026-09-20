# Chinos

Chinos is the Spanish bar game of bluff, for iPhone and iPad. Every player hides
nought to three coins in a fist, then calls in turn what they think the total across
all the hands is. You cannot call less than you are holding, and you cannot repeat a
number somebody has already called. Whoever names the exact total wins the round.

Play on one device against the computer, or with the people around you — devices find
each other in the room, with no account, no server and no internet.

In English it is *Spoof*, played with coins. In Spanish it is *Chinos*, played with
pebbles. It follows your device's language.

Originally released for Windows Phone in 2013, now ported to iOS.

## Pages

- [Support](Support) — how to play, FAQ and how to reach us
- [Privacy Policy](Privacy-Policy) — what we collect (nothing)
- [Conditions](Conditions) — conditions of use

## Support

Chinos is free, with no ads and no tracking. If it is useful to you, a donation helps
keep it maintained:

[![Donate with PayPal button](https://www.paypalobjects.com/en_US/i/btn/btn_donate_LG.gif "PayPal - The safer, easier way to pay online!")](https://www.paypal.com/donate/?hosted_button_id=W48JKCX5UXTBN)

Looking for help rather than a way to donate? See [Support](Support).

## For developers

The source is at
[github.com/n0wh3r3-man/chinos](https://github.com/n0wh3r3-man/chinos). These pages
document how it is put together and how it was ported:

- [Rules](Rules) — the rules as implemented, and both match formats
- [Architecture](Architecture) — the MVVM layering and what each layer may import
- [Porting Notes](Porting-Notes) — what the Windows Phone original did, and what replaced each piece
- [Multiplayer](Multiplayer) — the nearby-play protocol and its failure handling
- [Building and Testing](Building-and-Testing) — generating the project, building, running, testing
- [Localisation](Localisation) — the bilingual string catalog and the locale-dependent artwork
- [Assets](Assets) — where each image came from and how it was prepared

At a glance: Swift 6 with strict concurrency, SwiftUI, iOS 17 and above, bundle id
`eu.nowhereman.chinos`, MultipeerConnectivity for nearby play, English and Spanish.

## Credits

Original game, artwork and wording by *no where man*
([nowhereman.eu](http://www.nowhereman.eu)).
