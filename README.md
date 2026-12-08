# MDash Layout Editor

Design dashboards for **MDash 2**, the MaxxECU phone app, on your computer. Drag gauges, lights and readouts onto a page, preview it with a simulated engine, then save a `.mdash` file and import it on your phone.

### ▶ [Open the editor](https://goat-offroad.github.io/mdash-layout-editor/)

![The editor with the Street starter layout: widget types on the left, the phone-sized page in the middle, and the selected RPM gauge's settings on the right](docs/screenshot.png)

It runs in your web browser. There's nothing to install and no account to make, and your files never leave your computer.

> **Made for MDash 2.0**, which is in beta at the time of writing. Layouts for the old MDash 1.x (`.mecu` files) are a different format.
>
> **This is a community tool, not made or supported by MaxxECU.** Please don't contact MaxxECU about it; [report problems here](https://github.com/goat-offroad/mdash-layout-editor/issues) instead. Always check a layout on your phone before you rely on it in the car.

## Quick start

**You need [MTune](https://www.maxxecu.com) installed** on the computer. MTune is MaxxECU's free Windows tuning software, and the editor reads the ECU's channel list from it.

1. **[Open the editor](https://goat-offroad.github.io/mdash-layout-editor/)** in Chrome or Edge on a computer. A short guided tour walks you through the steps below. You can take it again any time from **?** → **Take the setup tour**.
2. **Load channels:** click **Load channels** and pick `ecuRealtimeDataDefinitions.xml` in your MTune folder (see [Getting the channel list](#getting-the-channel-list)). You only do this once. It gives the editor the ECU's channel names and units.
3. **Import your tune** (optional): click **Import tune** and pick your MTune file (`.MaxxECU-save`). Channels then show the names you gave them, e.g. "OilFan" instead of "GPO out 25".
4. **Pick your phone's screen** from the list above the page, so the page is the same size as on your phone. For an Android head unit or tablet, choose **Custom…** and enter its resolution and density.
5. **Build your dash:** start from **New… → Street starter** or a blank layout. Click a widget type on the left to add it, drag it into place, and set its channel and options on the right. Press **▶ Run** to watch it work.
6. **Name and save:** type a file name next to **Save .mdash**, click it, and copy the file to your phone or head unit (USB, Google Drive, or email it to yourself).
7. **On the phone, in MDash 2:** open the menu → **App settings** → **Backup** → **Export / Import**.
   - First tap **Export** to back up your current layouts: **importing replaces all of them.**
   - Then tap **Import** and pick your `.mdash` file.

## What you can do

- **Every MDash 2 widget:** text, analog, half and small gauges, twin gauge, bar, deviation bar, liquid gauge, shift light, warning light, indicator, value → text, value table, switch, clock, scatter plot, GPS track and image. Each is drawn to look like it does in MDash, at your phone's size.
- **Themes and gauge styles:** edit MDash's theme colours, gauge style (Modern, Classic, Sport, LED ring, Neon, Gen2) and needle shape on the page settings, or give one widget its own style under **Look**. The preview redraws in that style. Choose which theme is active on the phone, under App settings → Themes.
- **Easy layout:** snap guides, resize handles, multi-select, align and distribute, copy and paste, undo, and arrow keys to nudge.
- **All the settings:** scales and ticks, colour zones, warning-light conditions, value-to-text mappings, value-table rows, shift-light zones, colours, images and shadows.
- **Pages:** landscape and portrait pages, several of each, a startup page, backgrounds, and "copy this page to portrait".
- **Edit what you have:** open a `.mdash` exported from MDash 2 and tidy up a layout you started on the phone.
- **Test before the car:** **▶ Run** drives the dash with a simulated engine. Turn the key, start it, blip the throttle, or run a drive cycle through the gears. Fault buttons (overheat, low oil pressure, lean) check that your warning lights work. Set **Pressure** to the unit your phone uses (MDash's Units setting) so pressure gauges and warnings read as they will in the car. With your tune loaded, it uses your rev limiter, gear ratios, shift points, fan temperatures, warnings and output rules.
- **Understand your tune:** with your tune loaded, click **View tune**:
  - **Your sensors** lists every input you named in MTune with its calibration (volts → value), filter and failsafe, and the outputs and warnings it switches.
  - **Selected widget** shows what the ECU does with that widget's channel, next to the widget's own settings. Use it when a gauge or light doesn't do what you expect.
  - **Outputs & warnings** lists your GPO output rules and warning limits, and **All settings** searches the whole tune.
- **Autosave:** your work is kept in the browser between visits. Use **Save .mdash** to keep a real copy.

## Getting the channel list

The editor doesn't include any of MaxxECU's files, so it reads the channel names and units from **your own copy of MTune**, which every MaxxECU owner has. Click **Load channels** and pick this file:

```
C:\Program Files (x86)\MaxxECU MTune\ecuRealtimeDataDefinitions.xml
```

The browser remembers it, so you only do this once. After you update MTune, load it again to pick up any new channels.

- **No MTune on this computer?** Copy that one file from a computer that has it. You can still build layouts without it, but channels show as numbers and tune names don't appear.
- **The classic MDash 1.x APK** works too, if you have it. MDash 2's APK doesn't contain the channel list.
- The file is only read on your computer. Nothing is uploaded.

## Troubleshooting

| Problem | What to do |
|---|---|
| MDash says **"Import failed: invalid or corrupted file"** | Please [report it](#reporting-a-problem) and attach the layout, renamed to `.zip`. Your phone's layouts are unchanged. |
| The layout is the wrong size or in the wrong place on the phone | Pick your phone's screen in the bar above the page. If it isn't listed, choose **Custom…** and enter its resolution and density. |
| Channels show as numbers like `#61` | Load the channel list: see [Getting the channel list](#getting-the-channel-list). |
| A gauge or light doesn't behave as expected | Select it and click **Tune settings for this channel** to compare it with your tune. |
| My work disappeared | Autosave belongs to one browser on one computer, and clearing browsing data deletes it. Keep your `.mdash` files. |
| Something looks different on the phone | The preview is a close copy of MDash 2, not exact. The phone is always right. |

## Reporting a problem

Click the **🐞** button in the editor. It fills in a bug report and opens it on GitHub, where you check it and press **Create** (you need a free GitHub account). Or [open an issue](https://github.com/goat-offroad/mdash-layout-editor/issues) directly.

- **Attach the layout** if the problem is with one. It makes fixing it much easier. GitHub doesn't accept `.mdash` files, so rename it to `.zip` first (it's the same file), or click **Save layout for GitHub** in the 🐞 dialog.
- **Don't attach your tune file.** It contains your ECU's serial number.

## Privacy

Everything happens in your browser. Your layouts, the MDash APK and your tune are read on your computer and kept in the browser's own storage. Nothing is sent anywhere, except a bug report you choose to submit on GitHub.

## For developers

The whole editor is one file, `index.html`: plain JavaScript and SVG, with no build step and no dependencies. The `.mdash` format is described in [docs/mdash-format.md](docs/mdash-format.md).

Changes are listed in [CHANGELOG.md](CHANGELOG.md). To release, bump `APP_VERSION` in `index.html`, add the version to the changelog, merge to `main`, then tag it (`vX.Y.Z`) and publish a GitHub release.

Pull requests are welcome. Please don't commit any files from the MDash app or MTune: no APKs, no extracted channel lists, no tunes and no images from the app.

## License

MIT: see [LICENSE](LICENSE). MaxxECU, MDash and MTune are trademarks of their owner. This project isn't affiliated with or endorsed by MaxxECU.
