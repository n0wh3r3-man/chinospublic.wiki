# Assets

All artwork is the original's. This page records where each image came from and how
it was prepared, because several of the shipped Windows Phone assets were too small
for a modern screen and had to be rebuilt from the sources rather than upscaled.

Everything lives in `Chinos/Assets.xcassets`.

## Coin

The Windows Phone build shipped `coin_100.png` at **75 × 75** — fine for a 2013
screen at 1×, far too small for a coin drawn at ~76 pt on a 3× display.

The source folder also held `pound20coin1.jpg`, a **2048 × 2048** photograph of a
one-pound coin on a white background, which is clearly what the small asset was cut
from. The port rebuilds the coin from that instead:

1. Find the coin by treating low-saturation, high-value pixels as background. That
   gives a bounding box of (94, 82)–(1995, 1981).
2. Fit a circle to the box and inset it 6 px to kill the white fringe.
3. Build the alpha mask at 4× supersampling, so the edge is cleanly antialiased
   rather than stair-stepped.
4. Emit 120 / 240 / 360 px for 1× / 2× / 3×.

The saturation test alone was not usable as the mask — it covers only about 65% of
the coin, because the bright specular highlights on the gold are themselves
desaturated and read as background. Hence fitting a circle to the bounds instead of
using the mask directly.

## Stone

`stone_100.png`, **75 × 79** with alpha. Used for the Spanish locale, where the game
is played with pebbles.

There is a higher-resolution `stone.xcf` (830 × 870) in the original sources, but XCF
is GIMP's format and neither Pillow nor ImageMagick was available to read it here, so
the stone is a Lanczos upscale of the 75 px asset to 120 / 240 / 360 px. This is far
more forgiving than it would be for the coin: the stone is a soft, matte, irregular
object with no fine engraving and no hard edge, so the upscale is not noticeable at
the size it is drawn. **If you ever have GIMP to hand, re-export `stone.xcf` and
replace the image set — that is the one asset in the project that is not at native
resolution.**

## Hands

`hand_open.png` and `hand_close.png`, **768 × 1006** with proper alpha, used as-is
and resampled down for 1× and 2×. These are the only original assets that were
already big enough.

`HandView` fits the hand to whichever dimension runs out first:

```swift
let handWidth = min(geo.size.width * 0.74, geo.size.height / handRatio)
```

Sizing on width alone, which is the obvious thing to write, makes the hand taller
than its frame on a tall phone. Since SwiftUI does not clip by default, it then
spills out over the prompt above and behind the button below.

## App icon

Composed from `chinos_1000.png` (1000 × 800) — the original's logo: a white cupped
hand and three coins on green. Cropped to a 700 px square around the artwork, scaled
to 880 px and centred on a 1024 × 1024 canvas filled with the logo's own green,
sampled as `rgb(79, 162, 24)`. The padding keeps the hand and coins clear of iOS's
icon mask.

## Accent colour

`#A4C400` — the Windows Phone "Lime" accent the game shipped with, sampled from the
player tiles in the 2013 store screenshots (`wp_ss_20130504_0004.png`). It is
defined once, in `Theme.accent`, and as `AccentColor` in the asset catalog.

## Assets deliberately not carried over

| Left behind | Why |
| --- | --- |
| `Assets/*.png` (~60 Windows Phone Toolkit glyphs) | Replaced by SF Symbols: `hourglass`, `lock.fill`, `pencil`, `checkmark`, `trophy.fill`, `figure.walk.departure`. |
| `AppResLib.dll` and 40-odd `*.mui` files | These localised only the Windows Phone start-tile name. |
| `wp_ss_*.png` | 2013 store screenshots. Useful as reference, not shipped. |
| `*.xcf` | GIMP working files. |

## Regenerating

The asset preparation was one-off Python using Pillow and is not part of the build.
The steps above are the record of what was done; the produced PNGs are committed.
