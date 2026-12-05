# Sigenergy House Card

A standalone Home Assistant dashboard card for solar, house, battery and grid power. It can run alongside Genergy Dashboard: its Lovelace type is `custom:sigen-house-card`, not `custom:sigenergy-house-card`.

## Install

Requires Home Assistant 2026.11.0 or newer. Add `mebourne/sigenergy-house-card` as a custom **Dashboard** repository in Marketplace and install from its default branch. Marketplace registers `sigenergy-house-card.js` as a dashboard module. Reload the frontend, then select **Sigenergy House Card** in the card picker. If `/local/` was not available before the installation, Home Assistant may need a restart.

The `dist/` directory is the package: one editable JavaScript module and its artwork. No build or Genergy integration is required. The module retains Genergy’s pinned Lit import from `unpkg.com`.

## Configure

Use the native visual editor to choose a house style, select what controls the night artwork, set precision and battery ring thresholds, map entities, and toggle features. For example:

```yaml
type: custom:sigen-house-card
house_style: aus-house
dark_mode: sun
power_kw_dp: 2
soc_ring_low: 40
soc_ring_high: 70
entities:
  solar_power: sensor.solar_power
  load_power: sensor.house_power
  battery_power: sensor.battery_power
  battery_soc: sensor.battery_soc
  grid_active: sensor.grid_power
  sun: sun.sun
```

- `dark_mode: sun` follows the sun; the legacy `day` value does the same. Use `theme` to follow Home Assistant’s theme. The default artwork has a night variant only for the single-car scene with a vehicle present; `aus-house` includes both day and night layers.
- `power_kw_dp: 0` (default) auto-scales at 1,000 W. Values `1`, `2`, and `3` lock the kW decimals; at two decimals, magnitudes below 10 W display as `0.00 kW` and do not animate a directional flow.
- The battery ring is red below `soc_ring_low`, amber from low to just below `soc_ring_high`, green at high and above, and grey if SoC is unknown. Use integer percentages from 0 to 100 with low less than high. Invalid pairs fall back to 40/60.
- `interactive_house` opens Home Assistant’s native entity details, not Genergy’s custom modal.

Keep optional equipment, custom `house_styles` and `image_path`, colours, paths, `card_mod`, and other advanced options in YAML. Relative image names are resolved under the configured image path, and absolute URLs and paths are used as written.

For cable editing, set `edit_paths: true` in the card YAML. Drag points, pan or zoom, then use **Copy Paths** to copy the `paths` and `soc_ring_*` geometry. Paste the settings into the intended card and remove `edit_paths`. **Cancel** discards local changes and closes the editor; neither action writes the dashboard. If `edit_paths` remains enabled in YAML, a reload opens the editor again.

To migrate an existing Genergy card, leave Genergy installed, change only the intended card’s `type`, and set its two ring thresholds to match its previous Genergy settings. Keep the rest of that card’s YAML. Reverting the type (and removing the added thresholds) restores the previous card.

## Credits and licence

Derived from [Genergy Dashboard](https://github.com/SpengeSec/Genergy-Dashboard) by SpengeSec and its contributors, including Buddha, using [Martin Ebourne’s patched revision `98a369c`](https://github.com/mebourne/Genergy-Dashboard/commit/98a369ca7e69293420f450155771bd76300118bb). The six Australian house layers are the unchanged Australian single-storey renders introduced by Martin Ebourne in [fork commit `4c5ffc0`](https://github.com/mebourne/Genergy-Dashboard/commit/4c5ffc0); all other packaged artwork is unchanged from the pinned revision as well.

This extraction adds standalone packaging, registration, local display settings and the native Home Assistant editor, and removes Genergy’s shared settings and dashboard-save hooks. The original and this adaptation are licensed under [CC BY-NC-SA 4.0](LICENSE).
