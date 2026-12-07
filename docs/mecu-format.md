# The `.mecu` layout format

MDash imports and exports layouts as `.mecu` files. These notes come from studying how the app reads and writes them. They aren't official, so corrections are welcome.

## Two formats with the same extension

MDash uses `.mecu` for two different things:

- **The classic grid screen** (Setup → Layout Settings → Import/Export) writes **JSON**: settings plus `GUIItems`, where each widget is a JSON line holding `ItemIndex` (the channel), `GridPos` and `GridSize`.
- **The new theme-based dashboard** (in beta) uses the **XML** format described below. This editor writes that format.

Each screen rejects the other's files. In MDash 1.78 the new dashboard is hidden: tap the "Main Settings" heading on the Setup tab 10 times. It imports XML layouts, but pressing Save in its settings crashes the app, so a layout can't be applied in that version.

## Structure

A `.mecu` file is XML:

```xml
<MDashTheme Name="My Dash" Guid="…">
  <Images>           <!-- <Image Url="…" Data="base64 PNG"/> -->
  <ItemTypes>        <!-- <DashoType …/> widget templates -->
  <LandscapeScreens> <!-- <DashoScreen> → <DashoItem …/> -->
  <PortraitScreens>
</MDashTheme>
```

- MDash finds these four sections by tag name, so it doesn't matter what the root element is called.
- Each layout needs a unique `Guid`. The built-in themes use `theme0`–`theme4`, so a copy of one needs a new GUID before you import it. The editor does this for you when you save.
- An image is referenced by its `Url`. The `Data` attribute holds the PNG, base64-encoded.

## Widget types (`DashoType` index)

| Index | Widget |
|---|---|
| -1 | Screen |
| 0 | Board |
| 1 | Item |
| 2 | Label |
| 3 | Switch |
| 4 | Image |
| 5 | Settings button |
| 6 | Launcher button |
| 7 | Circular gauge |
| 8 | Linear gauge |
| 9 | Analog clock |
| 11 | State image |
| 12 | State image button |

## Values

- **Colours** are signed 32-bit ARGB integers, e.g. `-1` is opaque white.
- **Lengths** are a number with a unit:
  - `p`: pixels
  - `d`: dp (density-independent pixels)
  - `%w`, `%h` or `%`: a percentage of the parent's width or height
- **`MainValue`:** the value is inherited from the theme's `GaugeSettings*` defaults.
- **Angles:** 0° is 3 o'clock, and angles increase clockwise.

## Channels

`SelectedVehicleParamater` (spelled like that) is the channel's index in MDash's channel list, `assets/rtdata.json` in the app.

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

## State conditions

A condition is written as `channel**op**value`, e.g. `804**3**150` means channel 804 < 150.

| op | Meaning |
|---|---|
| 0 | = |
| 1 | ≠ |
| 2 | > |
| 3 | < |
| 4 | ≤ |
| 5 | ≥ |

`StateNABCRelation` combines up to three conditions:

| Value | Combination |
|---|---|
| 0 | off |
| 1 | A |
| 2 | A or B |
| 3 | A and B |
| 4 | A or B or C |
| 5 | A and B and C |

## Gauge drawing

- **Bars:** the inner radius is `Radius` and the thickness is `Width`.
- **Points:** `Rad` is the inner radius.
- **Needle:** it starts at `PointerRad` and is `PointerLength` long.
- **Linear gauges:** the gauge is centred on `LinearRange`.
