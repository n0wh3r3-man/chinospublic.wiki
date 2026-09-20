# Localisation

English and Spanish, as the original shipped. The Spanish is the original's own
wording from `AppResources.es.resx`, not a re-translation, and the English likewise
from `AppResources.resx`.

The two are not the same game on the surface. The original's English release was
*Spoof Game*, played with coins; the Spanish was *Chinos*, played with pebbles. Both
are preserved, artwork included.

| | English | Spanish |
| --- | --- | --- |
| Title | Spoof | Chinos |
| Prompt | How many coins? | ¿Cuántas piedras eliges? |
| Tournament | Tournament | Al mejor |
| Last lost | Last lost | El último pierde |
| Token artwork | `coin` | `stone` |

## The string catalog

Everything is in `Chinos/Resources/Localizable.xcstrings`, 81 keys, both languages
marked `translated`. Keys are dotted and grouped by screen: `menu.*`, `start.*`,
`lobby.*`, `game.*`, `action.*`, `bet.*`, `result.*`, `final.*`, `error.*`,
`settings.*`, `help.*`, `a11y.*`.

`CFBundleLocalizations` lists `en` and `es`.

## Interpolated keys need the specifier in the key

This is the one thing that will bite you. SwiftUI builds the lookup key from the
literal **including** the format specifier, so:

```swift
Text("game.round \(session.game.round)")
```

looks up `game.round %lld`, **not** `game.round`. A key named `game.round` is simply
never found, and the raw key appears on screen instead — which is exactly what
happened on the first run of this port.

`Int` interpolates as `%lld`, `String` as `%@`. The affected keys are named
accordingly:

```
start.opponents %lld
game.round %lld
game.waitingForCall %@
action.closeFist %lld
bet.youHold %lld
result.winnerIs %@
final.somebodyWon %@
final.somebodyLost %@
```

Where a phrase would rather not carry a number inside it, it is split instead. The
round total is a big numeral plus a separate caption (`result.onTheTable`) rather
than one interpolated sentence, which also means a two-digit total cannot push the
headline out of the panel.

## Locale-dependent artwork

`Token.imageName` picks the image set from the language, the way the original bound
its `Image.Source` to a localised `Picture` resource that held a filename:

```swift
enum Token {
    static var imageName: String {
        let code = Locale.current.language.languageCode?.identifier ?? "en"
        return code == "es" ? "stone" : "coin"
    }
}
```

## Text that wraps

Spanish runs longer than English, and a `Text` inside a stack that also holds a
full-width child can be handed its ideal single-line width, at which point it
truncates rather than wrapping. Every multi-line label therefore carries:

```swift
.fixedSize(horizontal: false, vertical: true)
```

Short labels that must stay on one line use `.lineLimit(1)` with
`.minimumScaleFactor(0.6)` — enough headroom for *Configuración* where *Settings*
would have fitted untouched.

## Adding a language

1. Add the `stringUnit` for it to every key in `Localizable.xcstrings`.
2. Add the code to `CFBundleLocalizations` in `project.yml`.
3. If the game is played with something other than coins or pebbles there, add an
   image set and extend `Token.imageName`.
4. `xcodegen generate`, then check the long strings still wrap — see
   [Building and Testing](Building-and-Testing) for switching the simulator's language.
