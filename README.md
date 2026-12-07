# MDash Layout Editor

A drag-and-drop dashboard designer for **MDash**, the phone app for MaxxECU engine management systems. You design layouts on your computer, save them as a `.mecu` file, and import that file in MDash.

> **Needs MDash's new dashboard (in beta).** The layouts this editor makes are for the new, theme-based MDash dashboard that MaxxECU has in beta. MDash's classic grid screen uses a different file format and won't import them. In the public MDash 1.78, the new dashboard is hidden and not finished: it can import a layout, but crashes when you try to apply it. Use the MDash beta.

> **Not affiliated with MaxxECU.** This is a community tool. It reads and writes MDash's own layout format, but MaxxECU doesn't make or support it. Use it at your own risk and check every layout on your phone before you rely on it.

**Use it in your browser: `https://<your-username>.github.io/mdash-layout-editor/`** *(replace this once GitHub Pages is on)*

## What it does

- Draws every MDash widget type: circular and linear gauges, labels, switches, images, state images, buttons and clocks. The preview is to scale for your phone or tablet.
- Lets you drag widgets, with snap guides, resize handles, multi-select, and align and distribute tools. Undo and redo are included.
- Has a channel picker with search across all of MDash's ECU channels. You can also make widgets change on conditions, e.g. turn red when oil pressure is below 1.5 bar.
- **Your car's own names:** load your MTune file (`.MaxxECU-save`), and the picker lists your inputs and outputs by the names you gave them in the tune, e.g. "OilFan" instead of "GPO out 25".
- **Run mode:** a simulated engine brings the dash to life before it ever goes in the car. You can turn the key, start the engine, blip the throttle, or let the drive cycle launch through the gears. Fault buttons (overheat, low oil pressure, lean) let you check that your warning lights trigger. With your tune loaded, the simulator copies its rev limiter, gear ratios, shift-light points, fan temperatures, warning system and GPO output rules, so the outputs and warnings switch where your ECU would switch them.
- Has landscape and portrait screens, several screens per layout, and custom images.
- Opens and edits layouts you've exported from MDash. Attributes the editor doesn't know about are kept exactly as they were.
- Autosaves in your browser. Nothing is uploaded anywhere: all files are read on your own computer.

## Getting started

1. Open the editor. It's a single HTML file, so you can use the GitHub Pages link above or download `index.html` and open it in Chrome or Edge.
2. **Load the MDash APK.** The editor doesn't include any of MaxxECU's files. It reads the ECU channel list and MDash's built-in templates from your own copy of the MDash Android app (the `.apk` file). You only need to do this once per browser; do it again when MDash updates.
3. Optional: click **Import tune** and pick your `.MaxxECU-save` file, so the channels show your car's names.
4. Start from a template or a blank layout, design it, and click **Save .mecu**.
5. Copy the `.mecu` file to your phone. In the MDash beta's new dashboard, tap the gear icon, then **Import from file**, then pick your layout under **Themes**.

## How it works

It's one self-contained file (`index.html`): vanilla JavaScript and SVG, with no build step and no dependencies. The `.mecu` format is described in [docs/mecu-format.md](docs/mecu-format.md).

## Contributing

Bug reports and layouts that don't import properly are very welcome: open an issue, and attach the `.mecu` if you can. **Please don't attach your tune file**: it contains your ECU's serial number.

Pull requests are welcome too. Please don't commit any files from the MDash app or MTune: no APKs, no extracted themes or channel lists, and no images from the app.

## License

MIT: see [LICENSE](LICENSE). MaxxECU, MDash and MTune are trademarks of their owner.
