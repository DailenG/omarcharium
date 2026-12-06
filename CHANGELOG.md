# Changelog

All notable changes are documented here. This project follows [Semantic Versioning](https://semver.org/).

## Unreleased

## [1.3.2] - 2026-12-05

### Fixed

- Launch the aquarium when no Foot configuration file exists. 1.3.1 exited before opening any aquarium on systems without `~/.config/foot/foot.ini`, including every Alacritty, Ghostty, and Kitty setup without one.

## [1.3.1] - 2026-12-05

### Fixed

- Fill large monitors edge to edge with Foot and Alacritty: launch them at 16pt with no padding, like Ghostty and Kitty, instead of the everyday terminal font that exceeded the renderer's 500-column limit and left an empty strip on the right.
- SURFACE in the control room now closes the control room after stopping the aquarium.

## [1.3.0] - 2026-12-05

### Added

- Abyss (near-black with bioluminescent accents), Sunset (warm gold), and Sepia palettes in the renderer and control room; palette chips wrap in a four-column grid so all seven fit the panel.
- Seafloor variety: scattered rocks, shells, and starfish, plus coral and swaying seaweed clusters that scale with reef density.

### Changed

- Redraw all eight fish at 14–15 columns with body shading, a highlighted eye, and uniform-width frames that mirror cleanly.
- Per-cell color markings for species whose signature colors were missing: the regal blue tang shows its yellow tail and dark palette band, bettas trail crimson fins, and puffers have a spotted back and pale belly.
- Replace the verbose dismissal footer with a single `↩` corner glyph, still shown only with the status display.

This release also carries the Omarchy 4.6 compatibility fixes listed under 1.2.0, which were not published separately.

## [1.2.0] - 2026-12-04

### Fixed

- Detect the Omarchy 4.6 native screensaver by process path and layer namespace instead of terminal client class.
- Remove dead terminal `--config-file` paths for alacritty, ghostty, and foot screensaver configs removed in Omarchy 4.6.
- Use dedicated `special:omarcharium-<monitor>` workspaces with explicit fullscreen instead of the removed `special:screensaver` window rule.

## [1.1.0] - 2026-10-25

### Fixed

- Open aquarium terminals on each monitor's visible special workspace under Omarchy 4.5; its new screensaver window rule otherwise parks them in a hidden workspace.

### Security

- Reject compositor monitor and workspace names outside a closed grammar before constructing Hyprland dispatch commands.
- Exclude agent instruction files from the distributed plugin while preserving local developer copies.

## [1.0.12] - 2026-09-30

### Security

- Render the selected backdrop filename as plain text in the control room, preventing Qt rich-text interpretation of crafted local paths and resolving the marketplace review blocker ([#4456](https://github.com/omacom/omarchy-plugin-marketplace/issues/4456)).

## [1.0.11] - 2026-09-30

### Changed

- Default the status display to off for a text-free reef, including backdrop notices; keep existing saved choices and the control-room toggle ([#7](https://github.com/DailenG/omarcharium/issues/7)).

### Security

- Preview only bounded, renderer-derived backdrops in the control room; pin selected image bytes before validation and conversion.
- Keep picker completion files private and scope duplicate-launch checks to the current user/session.

### Fixed

- Resolve the plugin's install directory from its QML file URL rather than the private `manifest.__sourceDir` field stripped by current Omarchy shells. Restores tray/IPC immersion and control-room data, launch, audio test, and backdrop selection ([#6](https://github.com/DailenG/omarcharium/issues/6)).
- Read the configured `idle.screensaver` timeout from `shell.json` instead of using the 150-second fallback for ordinary third-party plugins.
- Honor Omarchy's **Keep Awake** state for automatic immersion while retaining manual launch controls.
- Reconcile orphaned idle ownership, fail closed when stock-saver suppression cannot be confirmed, and honor pre-existing user toggles for automatic immersion ([#9](https://github.com/DailenG/omarcharium/issues/9), [#10](https://github.com/DailenG/omarcharium/issues/10)).
- Stage and validate the exact release tree while excluding checkout metadata from local plugin sync ([#8](https://github.com/DailenG/omarcharium/issues/8)).
- Restore the **Select Image** button label found missing during live desktop validation.

## [1.0.10] - 2026-09-02

### Added

- Independent controls for **Water Flow** and **Bubble Chirps** in both the ambient audio synthesis engine and control room UI.
- Configuration options `sound.water` and `sound.bubbles` with alias normalization (`waterFlow`, `waterEnabled`, `bubblesEnabled`).
- Ambient audio generation split allowing peaceful white-noise water textures without bubble chirps, or bubble bursts without continuous water motion.
- Descriptive channel status in `--audio-test` output.
- Documented the release and marketplace distribution workflow in `PUBLISH.md`.

## [1.0.9] - 2026-08-31

### Security

- Hardened audio and backdrop lock files against symlink traversal with no-follow opens, ownership checks, and private permissions.
- Replaced path-only idle-toggle ownership with matching per-instance markers so a user-replaced toggle is never removed.
- Bounded configuration reads to 256 KiB, terminal allocation to 500 × 200 cells, and derived-image caching to 16 files and 128 MiB.
- Forced ImageMagick to allowlisted decoders and isolated its bounded temporary storage.
- Pinned GitHub Actions to verified full commit SHAs and added a restrictive Content Security Policy to the project site.

### Changed

- Configuration, cache, runtime, and integration-state directories now enforce private user-only permissions.
- Image selection rejects invalid, non-local, multiline, and stalled picker results.

## [1.0.8] - 2026-08-31

### Added

- **Reef density** control (`art.reefDensity`, 0–100%) that proportionately scales coral structures (height, branch tiers, staghorns, table corals, anemones) and kelp columns across the seabed.
- Renamed control-room setting to **Reef Density** with full backward compatibility for previous configuration keys.

## [1.0.7] - 2026-08-31

### Added

- **Vegetation volume** control (`art.vegetationVolume`, 0–100%) scaling the height, density, and variety of kelp stalks and marine flora.
- Water column control-room slider with live adjustments.

## [1.0.6] - 2026-08-31

### Removed

- Removed experimental image-to-ASCII backdrop in favor of high-fidelity native hardware-accelerated raster backdrops (Ghostty/Kitty) and procedural Pelagic Field layers.

### Fixed

- Restored seamless backdrop selection in the control room without unwanted source switching.

## [1.0.5] - 2026-08-31

### Added

- Native right-click tray menu for opening the control room, starting an immersion, or reporting a bug.

### Changed

- Renamed the local information overlay to **Status Display** in user-facing copy to avoid implying collection or transmission.

## [1.0.4] - 2026-08-31

### Added

- ASCII-fied local image backdrop source with glyph, colour, and dither controls.
- Deterministic cell-aspect ImageMagick sampling, binary cache keyed by settings and geometry, and bounded ANSI output.
- Independent pelagic effects layer atop ASCII backdrops.
- `--ascii-preview` and deterministic `--snapshot` integration.

## [1.0.3] - 2026-08-31

### Added

- Omarchy-native image picker and control-room preview for custom aquarium backdrops.
- Bounded ImageMagick preprocessing with fit, dimming, atomic caching, and invalid-file fallback.
- Native negative-z raster placement in Ghostty and Kitty with an explicit plain-depth fallback elsewhere.

## [1.0.2] - 2026-08-31

### Added

- Optional palette-aware Pelagic Field background source.
- Independently configurable animated current, scanline, and depth-particle effects.
- Explicit background, effects, habitat, fish, and status-display layer model.

## [1.0.1] - 2026-08-31

### Added

- Optional pointer-motion dismissal while preserving click and keyboard exit behavior.
- Buffered SGR mouse-event classification with safe terminal-mode restoration.

## [1.0.0] - 2026-08-31

### Added

- TTE-inspired ANSI aquarium with eight independently configurable tropical species.
- Animated caustics, motes, bubbles, kelp, coral, sand, and depth-aware fish rendering.
- Lagoon, Midnight, Coral, and Phosphor palettes.
- Multi-monitor Omarchy launcher for Alacritty, Foot, Ghostty, and Kitty.
- Tray-hosted Quickshell control room with pointer and keyboard navigation.
- Inhibitor-aware idle activation that preserves Omarchy lock timing.
- Conservative ownership lifecycle for the stock-screensaver toggle.
- Optional single-leader procedural PipeWire ambience.
- Headless audio diagnostic with explicit raw PCM negotiation.
- Deterministic renderer snapshots, configuration normalization, and behavioral tests.
- Marketplace manifest, preview artwork, actual screenshots, contributor guide, security policy, and CI validation.

[1.3.2]: https://github.com/DailenG/omarcharium/releases/tag/v1.3.2
[1.3.1]: https://github.com/DailenG/omarcharium/releases/tag/v1.3.1
[1.3.0]: https://github.com/DailenG/omarcharium/releases/tag/v1.3.0
[1.2.0]: https://github.com/DailenG/omarcharium/commit/bf21a195e64b890692a001b1a8c9c36b74c893d9
[1.1.0]: https://github.com/DailenG/omarcharium/releases/tag/v1.1.0
[1.0.12]: https://github.com/DailenG/omarcharium/releases/tag/v1.0.12
[1.0.11]: https://github.com/DailenG/omarcharium/releases/tag/v1.0.11
[1.0.10]: https://github.com/DailenG/omarcharium/releases/tag/v1.0.10
[1.0.9]: https://github.com/DailenG/omarcharium/releases/tag/v1.0.9
[1.0.8]: https://github.com/DailenG/omarcharium/releases/tag/v1.0.8
[1.0.7]: https://github.com/DailenG/omarcharium/releases/tag/v1.0.7
[1.0.6]: https://github.com/DailenG/omarcharium/releases/tag/v1.0.6
[1.0.5]: https://github.com/DailenG/omarcharium/releases/tag/v1.0.5
[1.0.4]: https://github.com/DailenG/omarcharium/releases/tag/v1.0.4
[1.0.3]: https://github.com/DailenG/omarcharium/releases/tag/v1.0.3
[1.0.2]: https://github.com/DailenG/omarcharium/releases/tag/v1.0.2
[1.0.1]: https://github.com/DailenG/omarcharium/releases/tag/v1.0.1
[1.0.0]: https://github.com/DailenG/omarcharium/releases/tag/v1.0.0
