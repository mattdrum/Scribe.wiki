# Alpha

**[v0.1.0-alpha is out](https://github.com/mattdrum/Scribe/releases/tag/v0.1.0-alpha).** It is a GitHub pre-release, tagged on merge commit `c36bbbe9` (6 December 2026, America/New_York). The installers, APKs and web viewer bundle were built from `fda89aac` (the REPEAT reader fix and the earlier alpha batch) and are equivalent; the tag commit itself is documentation only.

The alpha is the core engine: the format, the Python reference and Rust decoder/renderer, and the viewer/editor app (Android, desktop and web).

## Download and install

Try the [browser preview](https://mattdrum.github.io/Scribe/) without installing anything.

Or download an installer from the [v0.1.0-alpha release](https://github.com/mattdrum/Scribe/releases/tag/v0.1.0-alpha) and check it against [SHA256SUMS](https://github.com/mattdrum/Scribe/releases/download/v0.1.0-alpha/SHA256SUMS) in that release. This is an alpha for testing.

**Windows**

- [SCRIBE_0.1.0_x64_en-US.msi](https://github.com/mattdrum/Scribe/releases/download/v0.1.0-alpha/SCRIBE_0.1.0_x64_en-US.msi)
- [SCRIBE_0.1.0_x64-setup.exe](https://github.com/mattdrum/Scribe/releases/download/v0.1.0-alpha/SCRIBE_0.1.0_x64-setup.exe)

**macOS (Apple silicon)**

- [SCRIBE_0.1.0_aarch64.dmg](https://github.com/mattdrum/Scribe/releases/download/v0.1.0-alpha/SCRIBE_0.1.0_aarch64.dmg)

**Linux**

- [SCRIBE_0.1.0_amd64.AppImage](https://github.com/mattdrum/Scribe/releases/download/v0.1.0-alpha/SCRIBE_0.1.0_amd64.AppImage)
- [SCRIBE_0.1.0_amd64.deb](https://github.com/mattdrum/Scribe/releases/download/v0.1.0-alpha/SCRIBE_0.1.0_amd64.deb)
- [SCRIBE-0.1.0-1.x86_64.rpm](https://github.com/mattdrum/Scribe/releases/download/v0.1.0-alpha/SCRIBE-0.1.0-1.x86_64.rpm)

**Android**

- [scribe-prealpha-arm64.apk](https://github.com/mattdrum/Scribe/releases/download/v0.1.0-alpha/scribe-prealpha-arm64.apk)
- [app-universal-debug.apk](https://github.com/mattdrum/Scribe/releases/download/v0.1.0-alpha/app-universal-debug.apk)

The arm64 APK is signed with a disposable test key from that build. A later build signed by a different key is not an in-place update. Check the package ID, version and signing certificate before updating, and do not uninstall an installation that has saved forms just to get past a signing conflict.

**Web viewer**

- [scribe-viewer-web.zip](https://github.com/mattdrum/Scribe/releases/download/v0.1.0-alpha/scribe-viewer-web.zip)
- Live preview: https://mattdrum.github.io/Scribe/

**Checksums**

- [SHA256SUMS](https://github.com/mattdrum/Scribe/releases/download/v0.1.0-alpha/SHA256SUMS)

## What's in the alpha

- The format and spec (`spec/scribe-1.0.md`), with conformance vectors that the Python and Rust decoders both pass.
- Decoder hardening: both implementations were fuzzed, the findings were fixed and kept as regression tests, and the resource limits in SPEC §21 are enforced. A REPEAT whose worst-case expansion would exceed the step budget is refused up front, with the usual safety-limit notice. Fuzzing is evidence of resilience, not proof of security.
- A reproducible baseline (pinned toolchains, commands and vector hashes in `BASELINE.md`).
- The viewer and editor in one app, with the Rust core compiled for native and WASM.
- A bundled basemap (Natural Earth) and the Tennessee regional pack, plus templates, themes and the starter pack. The template library is unsigned and app-bundled only. Update the app to get a new library. Alpha apps refuse separate downloads, imported packs and over-the-air library objects.
- The FM audio bulletin (SPEC §33): tested on simulated FM and acoustic channels, not yet on a real radio.
- Templates and themes (QSL cards, ICS forms), maps, schematics, charts, 3D and animation.

## Not in the alpha

- Dictionary and regional-pack expansion, and new specialized native instructions (frozen until the SMPL research has been evaluated).
- SMPL: research only.
- Retrieving dictionaries or packs over RF, quarantine and provisional installs: specified (SPEC §32.3.1), not implemented.
- QUILL: paused. It is a design and feasibility study, not an on-air mode. See [[QUILL-HF]] and [[QUILL-V]].
- A bundled POTA park list: fetched on the device instead, pending a read of the POTA terms.

## Known limits

- The Rust viewer does not yet draw form records (ext 68) or annotation overlays, and draws placeholders where the Python renderer draws basemap tiles. It tells the user with a notice rather than staying silent.
- A referenced message (reply or correction) is shown on its own, without threading.
- Credits are on the app's About screen only. The Python reference renderer still paints a credit plate.
- Resource-limit gaps: input length is not capped by the decoders, and limits count operations rather than seconds. A REPEAT that still fits the step budget can draw up to the 100,000-command cap, which takes about 3 s in the Python renderer. Embedded raster images are bounded only by Pillow or the webview.
- Reference-map place labels (town, county and state names) are sized in map units, so they grow with the map's zoom and can be oversized on zoomed-in template maps. The v0.1.0-alpha binaries still have this limit. It is fixed on main in [PR #152](https://github.com/mattdrum/Scribe/pull/152) and will ship in the next build.
- Unknown lower-case chunks are kept by the Rust editor so a file saves back byte for byte; a viewer skips them, as the specification requires.

The normative text remains the SCRIBE 1.0 draft in the code repository (`spec/`). These wiki pages are that text, split up. Experimental sections may still change; see `ROADMAP.md` in the repository.
