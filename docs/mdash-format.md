# The `.mdash` layout format (MDash 2)

MDash 2 exports and imports layouts as `.mdash` files (App settings → Backup → Export / Import). These notes come from studying how MDash 2.0 reads and writes them and from testing imports. They aren't official, so corrections are welcome.

## The file

A `.mdash` file is a zip archive:

| Entry | Contents |
|---|---|
| `layouts.json` | The pages and their widgets (below). |
| `widgets.json` | Custom widget definitions made in MDash's widget designer. Usually `[]`. |
| `themes.json` | Custom themes. Usually `[]`. |
| `meta.json` | The page sizes the layout was made for. |
| `images/<guid>.<ext>` | Pictures used by widgets and page backgrounds. |

`meta.json` looks like this:

```json
{"BackgroundImagePath":"","PagesOnly":false,"LandscapeWidth":914.2857,"LandscapeHeight":375.619,"PortraitWidth":411.42856,"PortraitHeight":878.4762}
```

The sizes are the page area in dp: the screen size divided by the density, minus MDash's title bar (about 35.8 dp) on the long side. MDash rescales a layout whose sizes don't match the phone.

**Importing replaces every layout on the phone.** If `layouts.json` can't be read, MDash says "Import failed: invalid or corrupted file" and keeps what it had.

## JSON rules

MDash reads the JSON with Newtonsoft.Json, using type names:

- An object that can be one of several classes (each widget, and each widget's `Settings`) starts with `"$type"`, holding the short class name, e.g. `"TextWidget"` or `"TextSettings"`. It must be the **first** property.
- Properties you leave out get their defaults, and properties MDash doesn't know are ignored.
- A value of the wrong type fails the **whole** import. Known traps:
  - `…Argb` colours (liquid gauge) are **unsigned** 32-bit numbers. A negative number fails.
  - `ClockSettings.Style` can't be `null`: leave it out.

## Pages (`layouts.json`)

An array of pages:

```json
{"Name":"Street","Widgets":[ … ],"Orientation":0,"BackgroundImagePath":"","IsStartupPage":true,"AutoSwitchRules":[],"IsWatchPage":false}
```

- `Orientation`: 0 is landscape, 1 is portrait. MDash shows the pages that match how the phone is held.
- `IsStartupPage`: the page MDash opens on.
- `BackgroundImagePath`: an `images/…` entry in the zip, or `""`.

## Widgets

```json
{
  "$type": "TextWidget", "SchemaVersion": 1, "IsSemetrical": false,
  "Id": "<guid>", "Type": 0, "Min": 0, "Max": 100, "DataIndex": 61, "Value": 0, "ValueText": "",
  "DisplayIndex": 0, "Orientation": 0,
  "Position": {"X": 10, "Y": 10}, "Size": {"Width": 140, "Height": 90},
  "Label": "RPM",
  "Settings": {"$type": "TextSettings", "Unit": "", "Format": null, "ShowMinMax": false},
  "ShowBackground": true, "ShowLabel": true,
  "ShadowEnabled": false, "ShadowAngle": 90, "ShadowDistance": 4, "ShadowSpread": 10, "ShadowColorHex": "#99000000",
  "ShowAsBoost": false, "BoostUnit": 0, "IsLocked": false, "CustomLabel": ""
}
```

- `Position` and `Size` are in dp from the top-left of the page area.
- `DataIndex` is the channel: its index in MDash's channel list (`rtdata.json`). `-1` means none.
- `Min` and `Max` are the channel's range. The scale a gauge shows is in its settings (`DisplayedMin` and `DisplayedMax`).
- `Label` is the channel's name, which MDash fills in itself. `CustomLabel`, if set, is shown instead.
- `DisplayIndex` is the widget's place in the page's list. Later widgets are drawn on top.

### Types

| `Type` | `$type` | Settings `$type` |
|---|---|---|
| 0 | `TextWidget` | `TextSettings` |
| 1 | `SwitchWidget` | `SwitchSettings` |
| 3 | `AnalogGaugeWidget` | `AnalogGaugeSettings` |
| 4 | `HorizontalBarWidget` | `HorizontalBarSettings` |
| 5 | `ShiftLightWidget` | `ShiftLightSettings` |
| 6 | `DeviationBarWidget` | `DeviationBarSettings` |
| 7 | `IndicatorWidget` | `IndicatorSettings` |
| 8 | `WarningLightWidget` | `WarningLightSettings` |
| 9 | `ScatterPlotWidget` | `ScatterPlotSettings` |
| 10 | `SmallGaugeWidget` | `SmallGaugeSettings` |
| 11 | `HalfGaugeWidget` | `HalfGaugeSettings` |
| 12 | `GpsTrackWidget` | `GpsTrackSettings` |
| 13 | `CustomWidget` | `CustomSettings` |
| 14 | `ValueMapperWidget` | `ValueMapperSettings` |
| 15 | `LiquidGaugeWidget` | `LiquidGaugeSettings` |
| 16 | `ClockWidget` | `ClockSettings` |
| 17 | `MultiValueWidget` | `MultiValueSettings` |
| 18 | `MultiGaugeWidget` | `MultiGaugeSettings` |
| 19 | `ImageWidget` | `ImageSettings` |

## Values

- **Colours:**
  - `…Hex` strings are `#AARRGGBB`, e.g. `#FFE04040`. An empty string means MDash's default.
  - `…Argb` numbers are unsigned ARGB, e.g. `4281298882`.
  - Gauge zone colours (`Zones[].Color`) are `#RRGGBBAA`.
- **Angles:** 0° is 3 o'clock, and angles increase clockwise. The analog gauge runs from 135° to 405° by default.
- **Scale:** on gauges, the tick numbers are divided by `Scale`, e.g. 1000 shows RPM as 0–8.
- **Images:** a path such as `images/<guid>.png` that names an entry in the zip. MDash copies the images to the phone and rewrites the paths when it imports.

## Settings worth knowing

- **Gauges:** `Zones` is a list of `{From, To, Color}`.
- **Warning light:** up to three conditions, A on the widget's channel and B and C on `DataIndexB` and `DataIndexC`, each with an operator and a threshold. Set `DataIndexB` or `DataIndexC` to `-1` to leave it out.
  - `Logic`: 0 A only, 1 A and B, 2 A and B and C, 3 A or B, 4 A or B or C.
  - Operators: 0 >, 1 <, 2 =, 3 ≥, 4 ≤, 5 ≠.
- **Indicator:** lit when `value Operator Threshold`. Operators: 0 =, 1 ≠, 2 >, 3 <, 4 ≥, 5 ≤ (a different order from the warning light).
- **Value → text:** `Mappings` is a list of `{From, To, Text}`, with `FallbackText` for anything else.
- **Shift light:** `Zone1`–`Zone3`, each `{StartRpm, LedCount, ColorHex}`, plus `MaxRpm`.
- **Value table:** `Rows` is a list of `{DataIndex, Label}`.
- **Twin gauge:** `Segments` is a list of two gauges, each with its own `DataIndex`, label, scale and zones.

## Channels

Indexes from 10000 up are the phone's own values:

| Index | Value |
|---|---|
| 10000 | GPS speed |
| 10001 | Date and time |
| 10002 | Date |
| 10003 | Time |
| 10004 | Phone battery |
| 10005 | ECU connection: 0 disconnected, 1 connecting, 2 connected |
| 10006 | Test gauge |
| 10007 | FPS |
| 10008 | DPS |
| 10009 | GPS satellites |
| 10010 | GPS status |
