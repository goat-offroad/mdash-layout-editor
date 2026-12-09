# Changelog

All notable changes to the MDash Layout Editor. Versions follow [Semantic Versioning](https://semver.org): a new feature bumps the middle number, a fix bumps the last one. Each version is tagged in git and published as a [GitHub release](https://github.com/goat-offroad/mdash-layout-editor/releases). The editor shows its version under **?**.

## [1.4.2] - 2026-12-09

### Fixed
- Widgets drawn in the **Modern** gauge style now use the theme's text and line colours. Before, Text, Value → text, Value table, Bar, Clock and gauge labels and values were drawn in fixed light greys and white, so on a light theme (e.g. a white background) their text disappeared. MDash itself showed them correctly.

## [1.4.1] - 2026-12-08

### Fixed
- **Low oil pressure** now keeps oil pressure low at any rpm, under about 60 kPa (9 psi). Before, it rose with revs and passed a typical 18 psi warning above about 5,500 rpm.
- The simulator drives cylinder head temperature (CHT) channels, a little above the coolant temperature. Before, they read the test value, about 980°C, which broke output rules that check CHT (e.g. a fan that runs only while CHT is below 200°C).

## [1.4.0] - 2026-12-08

### Added
- **Pressure** unit (kPa, psi or bar) in the Run bar. MDash shows pressures in the unit set under App settings → General → Units, so a layout built for psi has its gauge ranges and warning thresholds in psi. Pick the same unit here and the simulator feeds oil, fuel and manifold pressure in that unit, so a psi warning such as OIL P below 18 fires with **Low oil pressure**. The choice is remembered.

### Changed
- The Run readout shows oil pressure in the chosen unit, not always in bar.

## [1.3.1] - 2026-12-07

### Fixed
- Layouts can be attached to bug reports again. GitHub refuses `.mdash` files, so the 🐞 dialog's **Save layout for GitHub** saves the layout as a `.zip` (the same file), and the issue form says to rename a `.mdash` to `.zip`.
- **Open** also takes a layout saved as `.zip`, e.g. one downloaded from an issue.

## [1.3.0] - 2026-12-07

### Added
- The preview draws MDash 2's six gauge styles: Modern, Classic, Sport, LED ring, Neon and Gen2. They're taken from the theme's **Gauge style**, or from a widget's own **Look**.
- Needle shapes Default, Minimal and Big, from the theme's **Needle shape**.
- The version number, under **?** and in bug reports.
- This changelog.

## [1.2.0] - 2026-12-07

### Added
- Theme panel on the page settings: add, edit and delete the themes saved in the `.mdash` (colours, gauge style, needle shape). The preview uses the theme's colours.
- **Look** on gauges and lights: give one widget its own gauge style instead of the theme's.

## [1.1.0] - 2026-12-07

### Added
- **Drive cycle** runs up through every gear in the tune, then brakes back down through each gear to neutral.

### Fixed
- Run mode takes the gear ratios from the TCU settings when the gear comes over CAN, so automatic gearboxes show the right number of gears ([#1](https://github.com/goat-offroad/mdash-layout-editor/issues/1)).

## [1.0.0] - 2026-12-07

First public release to the MaxxECU community.

- Build MDash 2 `.mdash` layouts with every widget type, in landscape and portrait.
- Channel names and units from MTune's channel list; names from your tune.
- Run mode with a simulated engine, driven by your tune's settings.
- Tune viewer: your sensors, outputs and warnings, and all settings.
- Guided setup tour, and a bug report form.

[1.3.1]: https://github.com/goat-offroad/mdash-layout-editor/compare/v1.3.0...v1.3.1
[1.3.0]: https://github.com/goat-offroad/mdash-layout-editor/compare/v1.2.0...v1.3.0
[1.2.0]: https://github.com/goat-offroad/mdash-layout-editor/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/goat-offroad/mdash-layout-editor/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/goat-offroad/mdash-layout-editor/releases/tag/v1.0.0
