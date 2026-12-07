# MDash Layout Editor

A drag-and-drop dashboard designer for **MDash 2**, the phone app for MaxxECU engine management systems. You design layouts on your computer, save them as a `.mdash` file, and import that file in MDash.

> **Made for MDash 2.0** (in beta at the time of writing). MDash 2 has its own on-phone editor; this one is for when you'd rather lay out a dash with a mouse on a big screen. Layouts for the old MDash 1.x (`.mecu`) are a different format: MDash 2 can import those itself.

> **Not affiliated with MaxxECU.** This is a community tool. It reads and writes MDash 2's own export format, but MaxxECU doesn't make or support it. Use it at your own risk and check every layout on your phone before you rely on it.

**Use it in your browser: `https://<your-username>.github.io/mdash-layout-editor/`** *(replace this once GitHub Pages is on)*

## What it does

- Has all of MDash 2's widget types: text, analog, half, small and twin gauges, bar, deviation bar, liquid gauge, shift light, warning light, indicator, value → text, value table, switch, clock, scatter plot, GPS track and image. Each is drawn to look like it does in MDash, to scale for your phone or tablet.
- Lets you drag widgets, with snap guides, resize handles, multi-select, and align and distribute tools. Undo and redo are included.
- Edits each widget's settings: scale, ticks and angles, colour zones, warning-light conditions (A/B/C with and/or), value-to-text mappings, value-table rows, shift-light zones, colours, images and shadows. Anything it has no field for can be edited as JSON.
- Has a channel picker with search across all of MDash's ECU channels.
- **Your car's own names:** load your MTune file (`.MaxxECU-save`), and the picker lists your inputs and outputs by the names you gave them in the tune, e.g. "OilFan" instead of "GPO out 25".
- **Tune viewer:** with your tune loaded, **View tune → Your sensors** lists every input you named in MTune with its calibration (volts → value), filter, failsafe, and the outputs and warnings it switches. Or select a widget and click **Tune settings for this channel** to see what the ECU does with that channel: how its input is set up, which outputs and warnings switch on it and at what values (in real units), next to the widget's own settings. Use it when a gauge or light doesn't do what you expect. It also lists every GPO output rule and warning limit, and searches all of the tune's settings.
- **Run mode:** a simulated engine brings the dash to life before it ever goes in the car. You can turn the key, start the engine, blip the throttle, or let the drive cycle launch through the gears. Fault buttons (overheat, low oil pressure, lean) let you check that your warning lights trigger. With your tune loaded, the simulator copies its rev limiter, gear ratios, shift-light points, fan temperatures, warning system and GPO output rules, so the outputs and warnings switch where your ECU would switch them.
- Has landscape and portrait pages, several pages per layout, a startup page, page backgrounds, custom images, and "copy this page to the other orientation".
- Opens `.mdash` files exported from MDash 2, so you can tidy up a layout you started on the phone.
- Autosaves in your browser. Nothing is uploaded anywhere: all files are read on your own computer.

## Getting started

1. Open the editor. It's a single HTML file, so you can use the GitHub Pages link above or download `index.html` and open it in Chrome or Edge.
2. **Load channels** (optional but recommended). The editor doesn't include any of MaxxECU's files, so it reads the ECU channel names and units from your own copy of the **classic MDash 1.x** Android app (the `.apk` file). MDash 2's APK doesn't contain the channel list, but MDash 2 uses the same channel numbers. You only need to do this once per browser. Without it, channels show as numbers.
3. Optional: click **Import tune** and pick your `.MaxxECU-save` file, so the channels show your car's names. Then **View tune** shows the tune's settings.
4. Pick your phone's screen size, start from the Street starter or a blank layout, design it, and click **Save .mdash**.
5. Copy the `.mdash` file to your phone. In MDash 2, open the menu, then **App settings**, and under **Backup → Export / Import** tap **Import** and pick the file. Then close and reopen settings.

**Importing replaces the layouts on the phone.** Tap **Export** first if you want to keep what's there.

## How it works

It's one self-contained file (`index.html`): vanilla JavaScript and SVG, with no build step and no dependencies. The `.mdash` format is described in [docs/mdash-format.md](docs/mdash-format.md).

## Contributing

Bug reports and layouts that don't import properly are very welcome. The 🐞 button in the editor fills in a GitHub issue for you, or open one directly. Attach the `.mdash` if you can. **Please don't attach your tune file**: it contains your ECU's serial number.

Pull requests are welcome too. Please don't commit any files from the MDash app or MTune: no APKs, no extracted channel lists, and no images from the app.

## License

MIT: see [LICENSE](LICENSE). MaxxECU, MDash and MTune are trademarks of their owner.
