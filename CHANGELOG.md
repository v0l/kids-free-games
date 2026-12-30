# Changelog

All notable changes to Learn and Play Kids Games are listed here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and versions follow
[Semantic Versioning](https://semver.org/).

## [Unreleased]

## [0.1.6] - 2026-12-30

### Added

- Five learning games: Number Bonds, Share the Treats, Pattern Path, Phonics Pop and Word Builder, with spoken prompts and sounds for young players.
- Two puzzle games: Jigsaw and Sliding Tiles.
- Linux downloads now include a `.deb` package and an ARM64 (aarch64) tarball.

### Changed

- The menu lists the learning games first and shows three columns of tiles on phones.
- In Snake Clash a shield now protects only the snake that has it: a bigger shielded snake can still cut or eat an unshielded smaller one.
- The computer snakes in Snake Clash and Paper Land have newly trained brains.

### Fixed

- Desktop downloads ship the game's art, sound and models beside the program.
- The try again popup in Garden no longer covers the flower bed, and it holds still.

## [0.1.5] - 2026-11-17

### Added

- `--size`, `--dpi`, `--mm` and `--insets` flags and `scripts/dpi-shots.sh` render any screen at a phone's size, density and cutout on Linux.

### Fixed

- Results boards no longer squeeze player names to nothing on tall phones, and the report button is a 12 mm target.
- Ball Sort's win sheet lays out its stars, trophy and best row inside the panel.
- Level pickers in Runner, Helix, Ball Sort, Stack, Memory and Garden sit below their title ribbon.
- Snake Clash's results and tower screens have a Modes button instead of a second home button, and the new skin popup no longer covers the title.
- Runner and Helix have a Levels button on their results and win sheets.
- HUD chips in Paper Land, Fruit, Merge, Clash and Block Drop start to the right of the home button.
- Hints in Sky Jumper, 2048, Helix and Count no longer cover buttons, and the 2048 board clears them.
- Garden's Beds button no longer sits on the question, and Breakout's last level sheet has no empty button.

## [0.1.4] - 2026-11-13

### Added

- Open the Lane Runner with `?hitboxes` on the web (or `--hitboxes`) to draw the player and obstacle hit boxes.

### Fixed

- Snake and other results boards no longer put scores over player names, and the snake HUD chips hide under the results panel.
- The web build sizes buttons and text for phones on high density screens instead of drawing them about twice too big.
- Jumping over a barrier in Lane Runner now clears it.

## [0.1.3] - 2026-11-12

### Added

- You can link another device straight from the welcome screen, before making a profile.
- Snake has a spoken swipe intro, a smoother tube-shaped snake with a face, and a new board.
- Clash, Paper Land and Happy Hotel share one floating stick that appears where you touch.

### Changed

- Snake turns instantly, fast swipes inside a single frame now count, and a tap on the left or right half turns the snake.
- Runner swipes chain together, side taps change lane, and lane changes feel snappier.
- Menus, sheets, results, profile and link screens, game pickers and the top bars of the learning games are sized in real millimetres, so they look the same on phones and tablets.
- The Clash heading arrow is bigger.
- The screen rescales correctly when the window moves to a display with a different density.

## [0.1.2] - 2026-11-09

### Added

- Helix ball and tower pole, and Paper Land heads and debris cubes, are `.gcad` files (`helix_*`, `paper_*`) built at startup.
- Happy Hotel models (guests, staff, swimmers, furniture, cars, coins) are `.gcad` files in `assets/models/`, built at startup by gcad-bevy and recoloured per guest by part name. A guest is 1696 triangles instead of 4952.
- The release workflow builds a signed Android App Bundle (`kids_games-<tag>-android.aab`), signed with the Play upload key from the `PLAY_UPLOAD_*` secrets.
- The macOS build ships a `KidsGames.app` in a `.dmg` next to the tar.gz.
- `scripts/release-apple.sh` builds the signed iOS IPA and the sandboxed Mac App Store `.pkg` on the Mac and copies them to `dist/`.

### Changed

- Removed the unused `Ball`, `Cylinder`, `Cone` and `Tube` shapes and their mesh builders from `game3d.rs`; every fixed model now comes from `.gcad`. Web wasm 3.9 KB smaller, Android arm64 APK 0.8 KB smaller, iOS simulator app unchanged.
- Every runner prop (barrier, hurdle, gate, train, coin, finish arch, road, five buildings) is built from its `.gcad` source by gcad-mesh at startup, like the hero and the trees. The 12 prebuilt GLBs, `art/3d/props/build.sh` and the glTF loader are gone; gcad is pinned to 888da75. The iOS app is 1.5 MB smaller, the Android APK 0.4 MB and the web bundle 2.0 MB.
- Models load through the `gcad-bevy` crate (v0l/gcad-engines 7d1fc40, gcad 75e25dd) instead of the game's own loader. `crates/app/src/gcad.rs` keeps only the fit settings and the startup warm-up. Desktop builds keep built models in `~/.cache/gcad/bevy`, so a second start has every model ready in about 25 ms instead of 485 ms. Web is 222 KB bigger, the APK 128 KB and the iOS app 160 KiB.

## [0.1.1] - 2026-11-07

### Changed
- The Android APK is signed with the same release key as agentbench, from the same four secrets (`SIGNING_KEYSTORE_BASE64`, `SIGNING_STORE_PASSWORD`, `SIGNING_KEY_PASSWORD`, `SIGNING_KEY_ALIAS`), and a build without them fails instead of falling back to the debug key.
- The release builds the arm64 APK only, named `kids_games-<tag>-android-arm64.apk`; the x86_64 emulator build is gone.

## [0.1.0] - 2026-11-07

### Added
- The games on Bevy 0.20 for Android, iOS, web and desktop, with the game logic in `kg_core` and the drawing in `kids_games`.
- Release builds from a pushed tag: Android arm64 APK, web bundle and desktop archives for Linux, macOS and Windows, with SHA-256 sums. `scripts/release.sh` builds the APK locally.
- The Android version name and version code come from the workspace version.

### Changed
- The game is licensed GPL-3.0-or-later, with the licences of the bundled art, sound and crates listed in `docs/LICENSES.md`.
- The hero, the trees and the runner props are built from gcad models when the game starts, and the `.glb` props come from `gcad export`.
