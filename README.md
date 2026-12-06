# Corkboard Studio Info Bar

Corkboard Studio Info Bar is an Obsidian plugin that adds a thin bar across the top of the window. It shows the note you are working on, its character and line count, how many notes your vault has, when the note was last changed, and the time.

It follows Obsidian’s colors, so it fits the default theme in light and dark mode. With the [Corkboard Studio](https://github.com/kobito-tools/Corkboard-Obsidian-Theme) theme, the same bar becomes a wooden bar with paper labels.

Corkboard Studio Info Bar is part of [kobito-tools](https://github.com/kobito-tools), a series of small Mac tools.

![The info bar with the default theme, light mode](docs/images/overview-light.jpg)

![The info bar with the default theme, dark mode](docs/images/overview-dark.jpg)

The screenshots were taken in a small vault of made-up notes, with Obsidian set to English.

## What it shows

| Label | Shows |
|---|---|
| Current note | Note name, vault name and folder |
| Count | Characters (spaces and line breaks are not counted) and lines. Shows “Reading view” when the note is not being edited |
| Vault | Number of notes, and how many were changed today |
| Last changed | When the current note was last changed |
| Clock | Today’s date and the time |

![The bar in light mode, dark mode, and with two labels folded](docs/images/bar.jpg)

- Click a label to fold it into a small round button. Click again to open it.
- Drag a label to change the order.
- The bar can also be used to drag the window around, like a title bar.

## Requirements

- Obsidian 1.5.0 or later, desktop only.
- Made and tested on macOS (Obsidian 1.15.1). It should work on Windows and Linux, but that has not been tested.

## Install

### From Community plugins

1. In Obsidian, open **Settings → Community plugins** and turn on community plugins if you have not already.
2. Click **Browse**, search for “Corkboard Studio Info Bar”, then click **Install** and **Enable**.

### By hand

1. Download `main.js`, `manifest.json` and `styles.css` from the [latest release](../../releases/latest).
2. Make a folder named `corkboard-studio-info-bar` in `.obsidian/plugins/` in your vault, and put the three files in it. `.obsidian` is a hidden folder; in Finder, press `⌘⇧.` to show it.
3. In **Settings → Community plugins**, click the reload button next to **Installed plugins**, then turn on **Corkboard Studio Info Bar**.

## Settings

There is no settings screen. The order of the labels and which ones are folded are saved in `data.json` in the plugin folder.

## Use with Corkboard Studio

[Corkboard Studio](https://github.com/kobito-tools/Corkboard-Obsidian-Theme) is a community theme that turns Obsidian into a wooden desk with cork boards. Install it from **Settings → Appearance → Themes → Manage**. When it is on, the bar is drawn as wood, the labels as paper slips, and folded labels as brass pushpins.

![The info bar with Corkboard Studio, light and dark](docs/images/with-corkboard-studio.jpg)

## Changing the look

The plugin’s `styles.css` uses selectors with zero specificity (except one rule that removes the extra tab padding Obsidian keeps for the macOS window buttons), so a theme or snippet can restyle the bar with plain class names. The size is set with three variables on `body`:

| Variable | Default | What it sets |
|---|---|---|
| `--cib-height` | `36px` | Height of the bar, and the space kept above the rest of the window |
| `--cib-inset-start` | `12px` (`80px` on macOS with the hidden window frame) | Space on the left, for the macOS window buttons |
| `--cib-inset-end` | `12px` | Space on the right |

Class names: `.corkboard-info-bar`, `.corkboard-info-kobito`, `.corkboard-info-widgets`, `.corkboard-info-widget` (with `.is-collapsed` and `.is-dragging`), `.corkboard-info-widget-icon` and `.corkboard-info-widget-label`. While the plugin is on, `body` has the class `corkboard-info-bar-active`.

## Known limitations

- Desktop only. It does not load in Obsidian on iPhone, iPad or Android.
- The labels are in English.
- The vault count is the number of Markdown notes. Other files, such as PDFs and images, are not counted.
- With Obsidian’s own title bar (**Settings → Appearance → Window frame style**), the bar has not been tested and may overlap it.

## Privacy

The plugin only reads your notes to count them. It does not change any files, does not use the network, and collects nothing.

## Issues

Bug reports and requests are welcome in [Issues](../../issues).

## License

Corkboard Studio Info Bar is released under the [MIT License](LICENSE).

The software is provided “as is”, without warranty of any kind. The author is not liable for any damage arising from its use. See [LICENSE](LICENSE) for details.

Corkboard Studio Info Bar is not affiliated with or endorsed by Obsidian.
