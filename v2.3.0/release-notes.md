## What's new in 2.3.0

### Added
- Covers screen: library coverage, pending decisions, weak covers, artist photos and history in one place. Open it from the library toolbar.
- Settings → Your files: what Gatefold writes to your music, and when (#33).
- Autotagging writes Album Artists, Original Year, Script and ASIN, like Picard.

### Changed
- Autotagging re-reads tags from the files before comparing.
- DSD/SACD files are analyzed one at a time, and never while one is playing.

### Fixed
- Various bug fixes.

<!-- gatefold:end -->

### Install

- **New:** run `Gatefold-Setup-2.3.0.exe`. It installs foobar2000 too if needed.
- **Have foobar2000:** open `foo_gatefold-2.3.0.fb2k-component` (or Preferences → Components → Install…).
- **On Gatefold 2.2:** Gatefold updates itself; run the installer once — the component changed too (DSD, autotagging).
- **On Gatefold 2.0 or 2.1:** update in Gatefold, then run the installer once: some fixes live in the component.
- **On Gatefold 1.x:** **Update now** in Gatefold, then **Install Gatefold 2.0**.

The headphone equalizer data comes from [AutoEq](https://github.com/jaakkopasanen/AutoEq) (MIT).

The installer is not code-signed yet: if SmartScreen warns, **More info → Run anyway**.

### SHA-256

```
2fedcbd5df9ee2f96af9411b9b3905cde2cf67c241b25e444f9ce34ef64447a4  Gatefold-Setup-2.3.0.exe
8b9eabcc388880179eb010022f079e27b06a80de33ae27bb7dd22d73f5f83047  foo_gatefold-2.3.0.fb2k-component
3d9ea9710c1d0f3a01d486bbc5a4a3828361e95d6002e26b49fb5fc38b0c821c  gatefold-theme-2.3.0.zip
```

<!-- gatefold:build=20261128192653-eb4851e9b3ec -->
