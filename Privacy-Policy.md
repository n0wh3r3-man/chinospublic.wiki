# Privacy Policy

**Coin Bluff** (*Chinos* in Spanish) collects nothing about you.

Last updated: 20 September 2026.

## The short version

There is no account, no sign-in, no analytics, no advertising, no tracking and no
server. The app never sends anything to us, because there is nothing for it to send
anything to.

## What stays on your device

| Data | Why | Where it lives |
| --- | --- | --- |
| The name you choose to appear as | So other players can tell whose hand is whose | Your device's own preferences. It defaults to your device name, and you can change it in Settings at any time. |
| Your gesture and vibration preferences | To remember how you like to play | Same |
| How many computer opponents you last played against | To deal the same table next time | Same |

That is the whole list. There is no game history, no score archive, no identifiers
and nothing tied to you as a person. Deleting the app removes all of it.

## What is exchanged when you play with people nearby

Nearby play uses Apple's **MultipeerConnectivity**, which connects devices directly
over Wi-Fi and Bluetooth. It does not go through the internet and it does not go
through us.

While a match is running, the devices at your table exchange only:

- the name you chose to appear as;
- a random identifier generated for that match, which is discarded when it ends;
- the state of the game — how many coins each player is holding, what each player
  has called, and the scores.

These connections are **encrypted** (the app requires encryption; it will not accept
an unencrypted session) and they reach only the devices you are playing with, in the
room with you. Nothing is stored on any of them afterwards.

Only the device that opened the table advertises anything. It publishes the service
name `_chinos-game._tcp` on the local network, along with whether the table is
private and whatever the table was named — and nothing else. Everyone else only
listens. iOS asks your permission the first time, and advertising stops as soon as
the match starts, the table fills up, or the table is closed.

A private table's code is **not** advertised. It travels inside the request to join
and is checked by the table being asked, so it is never broadcast to the room.

## Permissions the app asks for

| Permission | What it is used for |
| --- | --- |
| **Local network** | Finding tables in the same room, or advertising your own. Only while you are on that screen. |
| **Bluetooth** | The same, when there is no shared Wi-Fi. |
| **Motion** | Detecting the phone being laid flat, which closes your fist. Read moment to moment and never recorded. You can turn this off in Settings. |

The app asks for nothing else. It does not use the camera, microphone, photos,
contacts, calendars, location or notifications.

## Third parties

None. There are no SDKs in the app, no crash reporting service and no advertising
network. The 2013 Windows Phone original carried advertising; this version does not.

## Children

The app is a card-game-style pastime with no chat, no user-generated content, no
purchases and no data collection, so there is nothing for a child to disclose
through it.

## Changes

If this policy ever changes, the updated version will appear on this page with a new
date above.

## Contact

Questions about privacy: **info@nowhereman.eu**. See [Support](Support).
