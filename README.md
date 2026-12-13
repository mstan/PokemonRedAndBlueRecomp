# Pokémon Red and Blue

<img src="assets/boxart/red.png" alt="Pokémon Red boxart" width="200"> <img src="assets/boxart/blue.png" alt="Pokémon Blue boxart" width="200">

Pokémon Red and Blue on the shared **gbcllr** engine. This is the existing game repository with its history retained. It previously used a gb-recompiled fork (releases up to v0.1.1); the default branch now builds against the pinned gbcllr engine.

Adaptive overworld presentation, complete native actor poses and persistent wide color transitions. Battles and menus retain their original presentation. Optional Extended content is not included in player builds yet.

The shared **GB/GBC recomp-ui** provides the cover-art launcher, input and audio settings, and in-game Mods (`Esc`). Adaptive **Fit to screen** is enabled for a fresh profile. Existing player choices are preserved. Enhancements use native hooks and host services; they do not modify the supplied ROM.

## Screenshots

These screenshots are from earlier preview builds.

### Viewport sizes

#### Red

| Original | Landscape | Portrait |
| --- | --- | --- |
| ![Red — Original](docs/screenshots/red-normal.png) | ![Red — Landscape](docs/screenshots/red-landscape.png) | ![Red — Portrait](docs/screenshots/red-portrait.png) |

#### Blue

| Original | Landscape | Portrait |
| --- | --- | --- |
| ![Blue — Original](docs/screenshots/blue-normal.png) | ![Blue — Landscape](docs/screenshots/blue-landscape.png) | ![Blue — Portrait](docs/screenshots/blue-portrait.png) |

## Builds and current scope

Earlier preview builds and their validation notes are historical. The current source has been built and checked on Windows only; full game-content, connected-play and sustained performance qualification remain ongoing.

No gbcllr release has been published yet; the existing releases (up to v0.1.1) are the earlier gb-recompiled builds. Retain your profile when updating. ROMs, boot ROMs, generated cartridge data, user saves and compiled binaries are not committed here.

On first Play with no current save, the app automatically looks for the earlier
release's `Pokemon_Red_Blue.sav` (then the cartridge header title plus `.sav`)
beside the selected cartridge, beside this app, in this app's immediate sibling
folders, then in the cartridge folder's immediate sibling folders.
Red and Blue each adopt that one old file on their own first Play. The original
is kept and existing progress is never replaced. An old save is copied in once;
clearing the save afterwards starts fresh, and the launcher's save Import can
bring a file in again. Controls from the earlier
release start fresh; set your preferred bindings in Settings. Existing gbcllr
controls and progress are kept.

## Build from source

Requires the engine's documented CMake, Ninja, Python, compiler and SDL dependencies. Initialize the pinned engine with `git submodule update --init --recursive`, then use its shared title builder and packager:

```sh
python gbcllr/tools/package_game.py --manifest games.json \
  --rom "red=/path/to/owned/red.gb" \
  --rom "blue=/path/to/owned/blue.gb" \
  --build-dir build --review --jobs 3 --output preview
```

This produces one quick HLE app supporting both original cartridges. Select the cartridge you own in its launcher and choose Play; the app remembers it and uses the matching cover. No boot ROM is required. Startup, Mods, controls, generation and packaging come from the engine; this repository contains the title data and artwork.

Fresh profiles use Widescreen with Fit to screen. Existing aspect, mod and control choices and native saves stay in their per-cartridge profiles. Linked play uses the existing shared engine path; general connected-play qualification remains separate.

Optional native Extended content is not included in player builds yet.

| Variant | Model | Original cartridge SHA256 |
| --- | --- | --- |
| `red` | DMG | `5ca7ba01642a3b27b0cc0b5349b52792795b62d3ed977e98a09390659af96b7b` |
| `blue` | DMG | `2a951313c2640e8c2cb21f25d1db019ae6245d9c7121f754fa61afd7bee6452d` |

Native in-game saves and settings use the engine’s per-cartridge user profile. Back them up before changing installations. Save states are specific to a build. Artwork attribution is in [assets/boxart/README.md](assets/boxart/README.md).

## License

For this project's code covered by the [PolyForm Noncommercial License](LICENSE),
[PERMISSIONS.md](PERMISSIONS.md) grants standing permission for voluntary
donations, sponsorships, and advertising revenue, including support for broader
development initiatives. Payment must not buy access to the software, games
built with it, or their updates, features, or game content, including early access.

Matthew Stanley has authority from the relevant copyright holders to grant
these permissions for the project's PolyForm-covered code. Third-party
components and code explicitly licensed under other terms retain those terms.
