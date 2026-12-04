# Pizza Calculator

A fractions game, originally built in Adobe Flash (ActionScript 3), now playable in
modern browsers via the [Ruffle](https://ruffle.rs) Flash emulator — no plugins required.

## Play it

Served by GitHub Pages from the [`docs/`](docs/) folder. Once Pages is enabled
(Settings → Pages → Deploy from branch `main`, folder `/docs`), the game is live at:

```
https://<your-username>.github.io/<repo-name>/
```

## Repository layout

```
docs/                        <- the playable site (GitHub Pages serves from here)
  index.html                 <- loads Ruffle + the game SWF
  pizza-calculator-game.swf  <- the working game build (see note below)
  .nojekyll                  <- tells Pages to serve files as-is

source/                      <- original project files, preserved for future development
  actionscript/              <- helper AS3 classes (quiz, slice_group, slice_single, customer, DashedLine, ...)
  fla/                       <- Adobe Animate/Flash source (.fla)
  art/                       <- Photoshop (.psd) and image source
  pizza/                     <- older art + dated SWF builds
  swf-archive/               <- older/broken SWF exports + the original Flash embed HTML
```

## Important: which SWF actually works

The game shipped in `docs/` is a **copy of `source/pizza/pizza calculator_5_28_12.swf`**
(May 28, 2012) — the most complete build that still contains real code and all symbols
(`qswitch`, `plate_a`, `customer_a`, etc.).

The two files dated 2014 — `source/swf-archive/pizza calculator.swf` and
`pizza calculator game.swf` — look newer but are **broken exports**: they contain the
artwork but **no ActionScript and no symbol bindings**, so they load to a blank screen.
Don't ship those.

## Note for future development (tooling deferred)

- The working SWF's document class is named `pizzacalculator_5_28_12_fla.MainTimeline`,
  which implies it was built from a file named `pizza calculator_5_28_12.fla` — that exact
  `.fla` is **not in this repo**. The FLAs we do have are `pizza calculator.fla` (June 2012)
  and `pizza calculator game.fla` (March 2014, likely the source of the broken export).
  Confirm which `.fla` matches the working build before resuming development.
- Editing the `.fla` requires Adobe Animate (paid). A free path exists via the Apache
  Flex/AIR SDK, but would mean reconstructing the project from source.
- Ruffle only *runs* SWFs; whatever you build must still compile to a `.swf`, and is
  bounded by Ruffle's ActionScript 3 compatibility.

## Running locally

```
cd docs
python3 -m http.server 8777
# open http://127.0.0.1:8777/
```

(Ruffle needs real HTTP — opening `index.html` directly as a `file://` won't load the WASM.)
