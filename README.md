[![Support me on Ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/svenhamers)

# Battery Pack Card

[![Open your Home Assistant instance and open a repository inside the Home Assistant Community Store.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=SvenHamers&repository=battery-pack-card&category=plugin)

![Two batteries side by side](screenshot.png)

A visual Lovelace card for Home Assistant that renders a 4s–32s lithium battery pack — SOC silhouette, six headline stats, status pills for charge / discharge / balance / heater / dry contacts, a colour-coded per-cell array (voltage + internal resistance, tinted by deviation from pack average), min/max/avg/Δ summary line, and a temperature strip. Read-only: it never writes to the BMS.

Every region is clickable and opens the matching entity's more-info dialog.

**Warnings and alarms on your phone.** Switch on [**Alerts**](#alerts) in the card's editor and the card sets up the Home Assistant automations for you: cell difference, cell voltage, temperature, low SOC, BMS alarm and charge / discharge switched off, sent to the phones and services you tick. They follow the card: add a pack or change a threshold and they're updated.

**Lots of batteries, not much screen?** A full card per pack quickly fills a dashboard, especially on a phone or wall tablet. The same install also brings a second card, [**Battery Stacked Pack Card**](#battery-stacked-pack-card): all packs at a glance, drawn as battery cases stacked in a cabinet, and tapping one opens its full Battery Pack Card. Pick it under "Add card" like any other card.

## Works out of the box with…

…the [**jean-luc1203/jkbms-rs485-addon**](https://github.com/jean-luc1203/jkbms-rs485-addon) integration. The Basic configuration only needs a `prefix:` and you're done — all sensors, binary sensors, cell entities, temperatures and the alarm signals are derived automatically from that prefix and match the addon's default entity naming.

- **Pick your pack from a list.** The editor finds the add-on's packs in your Home Assistant and offers them in the prefix field (you can still type any prefix), and a new card starts with the first one, cell count included.
- **Multi-Pack ready.** In the add-on's upcoming Multi-Pack mode the pack is part of the name (`pack_1_bms_1`, `pack_2_bms_1`, …); that's just another prefix, e.g. `prefix: pack_1_bms_1`. The alarm entities are found automatically whether they follow the classic `<prefix>_<prefix>` naming or a new one; existing setups keep working exactly as before.

Using a different BMS? Use the **Advanced** tab to point each field at your own entities — every value on the card is independently overridable, including each individual cell.

## BMS_BLE-HA batteries (Bluetooth)

*Since 1.12.0.* Batteries read over Bluetooth by the [**BMS_BLE-HA**](https://github.com/patman15/BMS_BLE-HA) integration (JBD, Daly, JK, Seplos, EG4, … BMSes) work too. In the editor, pick the battery under **Or a BMS_BLE battery (Bluetooth)**: the card finds its entities by itself, takes over its name and cell count, and that's it. In YAML:

```yaml
type: custom:battery-pack-card
bms_ble_device: 0123456789abcdef0123456789abcdef   # the battery's device id; easiest picked in the editor
```

- **Found by device, not by name.** The entities are recognised by what they are (the integration tells Home Assistant), so renamed entities, every BMS_BLE version (some entity ids changed in 2025 and 2026) and every Home Assistant language work.
- **Cells and temperatures** come from the lists BMS_BLE puts on its *Delta cell voltage* and *Temperature* sensors. The MOSFET temperature is recognised as such; the other sensors become probes 1–4.
- **Lowest / highest cell** and their numbers come from the cells; **runtime** shows as `5h 30m`; the alarm badge follows the battery's *Problem* sensor; capacity shows what's left (and the total when the BMS reports its design capacity).
- The *Charge MOSFET*, *Discharge MOSFET*, *Balancer* and *Heater* sensors are disabled in BMS_BLE by default; enable them in Home Assistant and their pills appear.
- Every value can still be overridden with the usual `entity_*` settings.
- On the **Battery Stacked Pack Card**, BMS_BLE batteries are offered under *Packs found* next to JK add-on packs, and a bank can mix both.

Only cards with `bms_ble_device` set do any of this; every other card works exactly as before. Thanks to @mohrerao for the idea and the first version (#19).

## ESPHome JK-BMS RS485

For [ajvdw/esphome-jk-bms](https://github.com/ajvdw/esphome-jk-bms) (the `jk_rs485_bms` ESPHome component), pick the **ESPHome JK-BMS RS485** template. The prefix is the ESPHome sub-device name, lowercased with `-` turned into `_` (device `BMS-rechts` → `bms_rechts`):

```yaml
type: custom:battery-pack-card
name: BMS rechts
prefix: bms_rechts
template: esphome_jk_rs485
```

The cell count is read from the `cell count real` sensor, so an 8S pack on a 16-cell YAML shows 8 cells. In the editor, packs of this kind are listed in the prefix dropdown and the template is chosen for you.

| Card field | ESPHome entity |
| --- | --- |
| SOC / SOH | `battery capacity state of charge` / `battery soh valuation` |
| Voltage / current / power | `battery voltage` / `battery current` / `battery power` |
| Capacity | `battery capacity remaining` / `battery capacity setting` |
| Cycles / runtime | `charging cycles` / `battery total runtime` (seconds, shown as `1d 2h`) |
| Balance current | `balancing current` |
| Heating current (optional) | `heating current`, shown as a HEATING tile. Uncomment `heating_current` in your ESPHome YAML to get it |
| Cell summary | `cell average voltage`, `cell voltage min/max`, `cell delta voltage`, `cell voltage min/max cell number` |
| Cells | `cell voltage 01…` / `cell resistance 01…` |
| Pills | `status charging`, `status discharging`, `status balancing`, `status heating` (Heater) |
| Charge phase | `bms charging status` (text sensor), shown as the PHASE tile |
| Alarm | `bms errors` (text) and `battery total alarms active` (count) |
| Temperatures | MOS = `temperature powertube`, probes 1–4 = `temperature sensor 1–4` |

Not in the ESPHome example, so not shown unless you set an `entity_*` override: DRY1/DRY2, ambient temperature, balancer-enabled. Check the sign of `battery current`: if charging shows as discharging, set `invert_current: true`.

## Install

### Via HACS (recommended)

[![Open in HACS](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=SvenHamers&repository=battery-pack-card&category=plugin)

Click the badge above — it opens your own Home Assistant with the HACS custom-repository dialog pre-filled. Press **ADD**, then download **Battery Pack Card** from the HACS Frontend list and hard-refresh the dashboard.

Or do it manually: HACS → Frontend → ⋮ → Custom repositories → add `https://github.com/SvenHamers/battery-pack-card` with category **Lovelace** → install **Battery Pack Card** → hard-refresh (Ctrl/Cmd+Shift+R).

### Manual

1. Copy `battery-pack-card.js` and `battery-stacked-pack-card.js` to `/config/www/`.
2. Settings → Dashboards → ⋮ → Resources → add `/local/battery-pack-card.js` as type **JavaScript module**. Only this one: it loads the stacked card file itself.
3. Hard-refresh.

Without `battery-stacked-pack-card.js` the pack card works as usual; only the [stacked card](#battery-stacked-pack-card) is missing.

## Usage

Add via the UI: "Add Card" → search "Battery Pack Card", fill the form.

Or in YAML:

```yaml
type: custom:battery-pack-card
name: BMS Master
prefix: bms_master
alarm_prefix: bms_master_bms_master
cells: 16
```

The editor has two tabs:

- **Basic** — title, entity prefix, alarm prefix, cell count, and six toggles to show / hide each section.
- **Advanced** — per-entity overrides for every field, plus per-cell overrides and a pattern shortcut. See [Advanced configuration](#advanced-configuration).

## Configuration (Basic)

If you use the JK-BMS RS485 addon, `prefix` is the only required field.

| Option              | Type    | Default                     | Description                                                   |
| ------------------- | ------- | --------------------------- | ------------------------------------------------------------- |
| `prefix`            | string  | —                           | Entity prefix (e.g. `bms_master`). Optional if every `entity_*` override below is set instead. |
| `bms_ble_device`    | string  | —                           | A [BMS_BLE-HA](#bms_ble-ha-batteries-bluetooth) battery (its device id) instead of a prefix. |
| `name`              | string  | `<prefix>`                  | Title shown in the card header.                               |
| `alarm_prefix`      | string  | `<prefix>_<prefix>`         | Prefix for `*_alarm_status` / `*_alarm_active`. Blank: `<prefix>_<prefix>` when that exists, otherwise the card looks for alarm entities belonging to the prefix (e.g. with the add-on's Multi-Pack naming). |
| `cells`             | integer | `16`                        | Number of series cells to render (4–512).                     |
| `show_battery`      | bool    | `true`                      | Show the SVG battery silhouette with SOC fill.                |
| `show_stats`        | bool    | `true`                      | Show the stat tiles (voltage, current, power, balance, cycles, phase). Tiles whose sensor doesn't exist are hidden; without a power sensor, power is voltage × current. |
| `show_pills`        | bool    | `true`                      | Show charge / discharge / balance / heater / DRY1 / DRY2 status pills. Pills whose sensor doesn't exist are hidden; each can also be switched off, see [Status pills](#status-pills). |
| `show_cells`        | bool    | `true`                      | Show the per-cell voltage + resistance grid.                  |
| `show_cell_resistance` | bool | `true`                    | Show the internal resistance under each cell's voltage. Hidden anyway when your BMS has no resistance sensors (e.g. Seplos), unless `show_missing` is on. |
| `show_summary`      | bool    | `true`                      | Show the min / avg / max / Δ summary line.                    |
| `show_temperatures` | bool    | `true`                      | Show the temperature strip (MOSFET + up to 4 probes, ambient temperature next to the heading). Tiles whose sensor doesn't exist are hidden. |
| `show_missing`      | bool    | `false`                     | Also show tiles, pills and lines for sensors that don't exist (as `0`, `OFF` or `—`), the way the card worked before 1.8. Off: they're hidden. |

## Advanced configuration

Every visible field on the card can be independently re-pointed to any entity in your Home Assistant — handy if your BMS uses a different naming scheme, if you want to mix sensors from multiple sources, or if some fields don't exist on your hardware. Any override left blank falls back to the prefix-derived default from the Basic tab.

In the dashboard editor open the card's "Edit" dialog and switch to the **Advanced** tab; you'll see grouped HA entity-pickers for every field. In YAML use any of the keys below.

### Templates instead of entities

Any entity setting (including per-cell overrides and the cell patterns) can hold a [Home Assistant template](https://www.home-assistant.io/docs/configuration/templating/) instead of an entity ID. Home Assistant renders it and the card uses the result as if it were the entity's state, updating live; unit detection, colouring and formatting work on it as usual. Clicking a templated value opens the first entity the template uses.

In the visual editor, press **{ }** next to a field to switch it from an entity picker to a template editor (with entity autocomplete); a field that held an entity starts as `{{ states('that.entity') }}`. Press it again to go back: a plain `{{ states('x') }}` turns back into the entity.

```yaml
# Runtime reported in seconds: show hours instead
entity_runtime: "{{ (states('sensor.bms_master_runtime') | float(0) / 3600) | round(1) }} h"
# Cells reported in mV by a sensor the card can't detect: convert per cell ({nn} still works)
cell_voltage_pattern: "{{ states('sensor.pack_cell_{nn}') | float(0) / 1000 }}"
```

### Pack metrics

| Key                          | Default (when `prefix: X`)                   | Description                  |
| ---------------------------- | -------------------------------------------- | ---------------------------- |
| `entity_soc`                 | `sensor.X_soc_pourcentage`                   | State of charge (%).         |
| `entity_soh`                 | `sensor.X_soh_pourcentage`                   | State of health (%).         |
| `entity_pack_voltage`        | `sensor.X_tension_totale_volt`               | Pack voltage (V).            |
| `entity_current`             | `sensor.X_courant_total`                     | Pack current (A).            |
| `entity_power`               | `sensor.X_puissance_totale`                  | Pack power (W or kW).        |
| `entity_balance_current`     | `sensor.X_balance_courant`                   | Balance current (A).         |
| `entity_cycles`              | `sensor.X_nombre_cycle`                      | Cycle count.                 |
| `entity_capacity_remaining`  | `sensor.X_capacite_restante_ah`              | Remaining capacity (Ah).     |
| `entity_capacity_total`      | `sensor.X_capacite_batterie_ah`              | Total capacity (Ah).         |
| `entity_runtime`             | `sensor.X_total_runtime_formatted`           | Pre-formatted runtime text.  |
| `entity_charge_phase`        | `sensor.X_charge_status_text`                | Charge phase (Bulk / Absorb / …). |

### Cell summary

| Key                          | Default                                      | Description                  |
| ---------------------------- | -------------------------------------------- | ---------------------------- |
| `entity_cell_voltage_avg`    | `sensor.X_cell_voltage_average`              | Average cell voltage (V).    |
| `entity_cell_voltage_min`    | `sensor.X_cell_voltage_min_value`            | Lowest cell voltage (V).     |
| `entity_cell_voltage_max`    | `sensor.X_cell_voltage_max_value`            | Highest cell voltage (V).    |
| `entity_cell_voltage_delta`  | `sensor.X_cell_voltage_delta`                | Max − min (V).               |
| `entity_cell_min_number`     | `sensor.X_cell_voltage_min_number`           | Index of the lowest cell.    |
| `entity_cell_max_number`     | `sensor.X_cell_voltage_max_number`           | Index of the highest cell.   |

### Status

| Key                          | Default (when `alarm_prefix: Y`, `prefix: X`) | Description                  |
| ---------------------------- | --------------------------------------------- | ---------------------------- |
| `entity_alarm_status`        | `sensor.Y_alarm_status`                       | Alarm status text.           |
| `entity_alarm_active`        | `binary_sensor.Y_alarm_active`                | Any alarm currently active.  |
| `entity_switch_charge`       | `binary_sensor.X_switch_charge`               | Charge MOSFET ON / OFF.      |
| `entity_switch_discharge`    | `binary_sensor.X_switch_decharge`             | Discharge MOSFET ON / OFF.   |
| `entity_switch_balance`      | `binary_sensor.X_switch_balance`              | Balancer enabled by user.    |
| `entity_balance_active`      | `binary_sensor.X_balance_action`              | Balancer actively balancing. |
| `entity_heating`             | `binary_sensor.X_heating`                     | Heating element on / off.    |
| `entity_dry1`                | `binary_sensor.X_dry1_contact`                | DRY1 dry-contact relay closed / open. |
| `entity_dry2`                | `binary_sensor.X_dry2_contact`                | DRY2 dry-contact relay closed / open. |

The DRY contacts come from jkbms-rs485-addon 4.1.12 and later. The add-on names them after the bare BMS (`binary_sensor.bms_1_dry1_contact`) even where the other sensors carry a longer prefix (`bms_1_bms_…`), so when `binary_sensor.X_dry1_contact` doesn't exist the card also tries each shorter form of the prefix.

### Temperatures

| Key                          | Default                                      | Description                  |
| ---------------------------- | -------------------------------------------- | ---------------------------- |
| `entity_temp_mos`            | `sensor.X_mos_temp`                          | MOSFET / power-stage temp.   |
| `entity_temp_probe_1`        | `sensor.X_sonde_1_temp`                      | External probe 1 temp.       |
| `entity_temp_probe_2`        | `sensor.X_sonde_2_temp`                      | External probe 2 temp.       |
| `entity_temp_probe_3`        | `sensor.X_sonde_3_temp`                      | External probe 3 temp.       |
| `entity_temp_probe_4`        | `sensor.X_sonde_4_temp`                      | External probe 4 temp.       |
| `entity_temp_ambient`        | `sensor.X_ambient_temp`                      | Ambient temp, e.g. the environment probe of a Pace BMS. Shown next to the *Temperatures* heading. |

Only sensors that actually exist in Home Assistant get a tile; the remaining tiles share the row. So a BMS with just a MOSFET sensor and two probes shows three tiles, not five with 0° fillers. A sensor that exists but is `unavailable` shows `—`. The ambient temperature is not the battery: it is shown next to the heading instead of as a tile, does not count as the pack's hottest temperature and does not trigger the temperature alert.

The MOSFET tile is always shown, but the BMS runs much hotter than the cells and is allowed to, so the MOSFET doesn't count as the pack's temperature either: the stacked card's pack screens, its bank display and the temperature alert look at the probes only. Want it included? Turn on `temp_include_mos`. A pack without probes uses its MOSFET sensor anyway.

> **JK BMS: skip battery temperature 3.** On a JK BMS the third battery temperature is the same sensor as the MOS temperature, which is why the JK app only shows T1, T2, T4 and T5 next to the MOS (CMOS) temperature. If your integration exposes five battery temperatures (e.g. *Temperature 01* to *05*), point probes 1–4 at temperatures **1, 2, 4 and 5**, not 1–4; otherwise the card shows the MOS temperature twice and misses T5.

### Per-cell entities

For each cell `n` (1..`cells`) the card resolves the voltage and resistance entities in this order:

1. **Explicit per-cell override** — `entity_cell_<n>_volt` / `entity_cell_<n>_ohm`
2. **Pattern shortcut** — `cell_voltage_pattern` / `cell_resistance_pattern`, with `{n}`, `{nn}`, `{nnn}`, … substituted by the cell index, zero-padded to the number of n's
3. **Prefix default** — `sensor.<prefix>_cell_<n>_volt` / `sensor.<prefix>_cell_<n>_ohm`

| Key                              | Description                                                  |
| -------------------------------- | ------------------------------------------------------------ |
| `entity_cell_<n>_volt`           | Voltage entity for cell `<n>`. Takes precedence over pattern and prefix default. |
| `entity_cell_<n>_ohm`            | Internal resistance entity for cell `<n>`.                   |
| `cell_voltage_pattern`           | Pattern for every cell's voltage entity. `{n}` → `1..N`, `{nn}` → `01..NN`, `{nnn}` → `001..NNN`. |
| `cell_resistance_pattern`        | Pattern for every cell's resistance entity.                  |
| `cell_temp_pattern`              | Optional temperature shown under each cell's voltage. BMSes report module temperatures, so a group of cells shares a sensor: cell `n` uses group `ceil(n / cell_temp_group_size)`, substituted for `{g}` / `{gg}` (zero-padded). Off when blank. |
| `cell_temp_group_size`           | Cells per temperature sensor for `cell_temp_pattern` (default `5`). |
| `entity_cell_<n>_temp`           | Temperature entity for cell `<n>`. Takes precedence over `cell_temp_pattern`. |

The Advanced tab shows individual entity-pickers for cells 1..N (changes when you adjust `cells`). **If your BMS uses an entity-naming scheme the patterns can't express** (e.g. mixed prefixes, hex indices, vendor-specific names), the per-cell fields are the bulletproof path — they accept any entity ID.

Example — use the BMS addon for most things, a shunt for power, and a zero-padded cell name:

```yaml
type: custom:battery-pack-card
name: My pack
prefix: bms_a
entity_power: sensor.shunt_power                              # use shunt instead of BMS-reported W
cell_voltage_pattern: sensor.bms_a_view_cell_voltage_{nn}     # 01..16 zero-padded
entity_cell_5_volt: sensor.special_probe_for_cell_5           # one-off override on top of the pattern
```

Example — a 150-cell traction pack with three-digit cell names and one temperature sensor per 5 cells:

```yaml
cells: 150
cell_voltage_pattern: sensor.ev_cell_{nnn}_voltage            # 001..150
cell_temp_pattern: sensor.ev_module_{gg}_temperature          # cells 1–5 → 01, 6–10 → 02, …
cell_temp_group_size: 5
```

Cell temperatures follow `temperature_unit`, like the temperature tiles, and are hidden when the sensor doesn't exist.

### Display

The card stores voltages internally in V and resistances in Ω. **Voltage units are detected automatically:** a lithium cell sits between roughly 1.5 V and 5 V, so a reading like `3331` can only be millivolts and `3.331` can only be volts. If the configured unit disagrees with the readings, the card uses the readings, ignores `cell_voltage_decimals` until the setting is fixed (decimals tuned against mis-scaled numbers would turn `3.331` into `3`), and logs a note in the browser console. The unit settings still apply until the first reading arrives, and set to match they silence the console note. Resistance units are not detected — set `cell_resistance_from` if your BMS reports mΩ.

| Key                          | Default | Description                                                  |
| ---------------------------- | ------- | ------------------------------------------------------------ |
| `cell_voltage_from`          | `V`     | Source unit for the per-cell voltage entities: `V` or `mV`. Overridden when the readings clearly say otherwise (see above). |
| `summary_voltage_from`       | *(same as cells)* | Source unit for the min / avg / max / Δ entities, if your BMS reports those in a different unit than the cells. Detected from min / avg / max; Δ follows them. |
| `cell_voltage_decimals`      | `3`     | Decimals shown for cell and summary voltages.                |
| `cell_resistance_from`       | `ohm`   | Source unit for cell resistances: `ohm` or `mohm`.           |
| `cell_resistance_decimals`   | `0`     | Decimals shown for the mΩ readout under each cell.           |
| `cells_max_columns`          | `8`     | Maximum cell tiles per row. 8 and 16-cell packs render as 1 or 2 full rows on any card wide enough. |
| `cell_font_size`             | `0`     | Cell voltage font size in px. `0` = automatic: 14 px, 13 px from 64 cells, 12 px from 96, so a dense grid's values fit their tiles. |
| `cells_min_width`            | `48`    | Minimum cell-tile width in px. When the card is too narrow for `cells_max_columns` tiles of this width, the grid wraps to fewer columns. |
| `temperature_unit`           | `auto`  | Temperature display: `auto` shows the value as Home Assistant reports it (HA converts temperature sensors to your unit system, e.g. °F), `C` or `F` converts. The tile colours always follow the real temperature, whatever the unit. |
| `temp_cold`                  | `5` °C / `41` °F   | Temperature tiles turn **blue** below this.   |
| `temp_warm`                  | `35` °C / `95` °F  | … **amber** from this (green in between).     |
| `temp_hot`                   | `50` °C / `122` °F | … **red** from this. The three are set in the unit the card shows (`temperature_unit`, or on `auto` Home Assistant's own unit); leave them blank for the defaults. Sorted before use; negative values are fine. |
| `temp_include_mos`           | `false` | Count the MOSFET sensor in the pack's hottest and coldest temperature, as shown on the stacked card and used by the temperature alert. Off: only the probes count. The MOSFET tile and its colours don't change. |
| `capacity_unit`              | `Ah`    | Capacity in the battery as charge, `Ah`, or as energy, `kWh` (e.g. `624.0 / 628 Ah` becomes `31.9 / 32.2 kWh` at 51.2 V). A capacity sensor that already reports Wh or kWh is used as is. |
| `nominal_voltage`            | *(cells × 3.2 V)* | Pack voltage used for kWh = Ah × V. Blank: LiFePO4's 3.2 V per cell, so 51.2 V for 16 cells. Set it for other chemistries, e.g. `58.8` for 16 NMC cells at 3.7 V. |
| `invert_current`             | `false`           | The card takes positive current as charging. If your BMS reports charging as **negative** (the card then says *discharging* while the battery charges), turn this on: it flips the sign of current and power. |

### Status pills

The charge, discharge, balance, heater and DRY1 / DRY2 pills only show when their sensor exists, so a BMS without a heater shows no Heater pill. To hide a pill whose sensor does exist, switch it off (in the editor under *Advanced → Status pills*):

| Key                   | Default | Description |
| --------------------- | ------- | ----------- |
| `show_pill_charge`    | `true`  | Charge switch pill. |
| `show_pill_discharge` | `true`  | Discharge switch pill. |
| `show_pill_balance`   | `true`  | Balance pill (active / ready / off). |
| `show_pill_heater`    | `true`  | Heater pill. |
| `show_pill_dry1`      | `true`  | DRY1 dry-contact pill. |
| `show_pill_dry2`      | `true`  | DRY2 dry-contact pill. |

The same goes for the rest of the card: stat tiles, temperature tiles, and the capacity and SOH lines in the battery only appear for sensors that exist. With only voltage, current and one temperature probe, that's all the card shows. Prefer to see everything, missing sensors included? Turn on `show_missing` (Basic tab: *Also show sensors that don't exist*); a pill you switched off above stays hidden.

### Cell colouring thresholds

How much spread is "normal" depends on the pack — a well-matched LiFePO₄ bank sits inside a couple of mV, while an older or larger bank may drift 10–20 mV and still be healthy. All five thresholds are in **mV** and live under *Advanced → Cell colouring* in the editor.

| Key              | Default | Description                                                         |
| ---------------- | ------- | ------------------------------------------------------------------- |
| `cell_dev_soft`  | `2`     | A cell more than this far from the pack average turns **yellow**.   |
| `cell_dev_warn`  | `5`     | … turns **orange**.                                                  |
| `cell_dev_bad`   | `10`    | … turns **red**.                                                     |
| `delta_warn`     | `5`     | Pack Δ (max − min) at or above this shows **amber** in the summary line. |
| `delta_bad`      | `15`    | Pack Δ at or above this shows **red**.                                |

Values may be fractional (`2.5`). They are sorted before use, so a mis-ordered config still produces usable bands, and any blank or invalid entry falls back to its default.

| Key            | Default | Description |
| -------------- | ------- | ----------- |
| `max_cell_red` | `false` | Swap the min / max highlight: the **highest** cell gets the red halo and red summary value, the lowest the green one. Useful when you mostly watch for the top cell running into overvoltage while charging (e.g. above 3.65 V on LiFePO₄). |

```yaml
# A bank that normally drifts ~10 mV: don't paint the whole card red.
cell_dev_soft: 5
cell_dev_warn: 10
cell_dev_bad: 20
delta_warn: 20
delta_bad: 40
```

> The cell tint is measured against the **pack average entity**. If that entity is missing or unavailable, the card uses the mean of the cell readings instead.

### Pack info

Notes that don't come from the BMS (cell model, installation date, terminal torque, breaker size, …) can be kept on the card itself. A **More info** button in the card's footer expands a list of label / value fields; admins get an **Edit** button to add, change, remove and drag-reorder fields. Changes save automatically.

The fields are stored in Home Assistant (the frontend's shared data store, **HA 2025.12 or newer**), not in the dashboard config, so:

- every user and device sees the same info, and edits on one device appear on the others straight away;
- only admin users can edit (enforced by Home Assistant); everyone else can read;
- the info survives restarts and is included in HA backups.

Info is kept **per battery pack**: by default it's keyed by the card's `prefix`, else its SOC entity, else its title. Several cards each keep their own info, and two cards showing the same pack share it. On older Home Assistant versions the button is simply not shown.

| Key         | Default | Description |
| ----------- | ------- | ----------- |
| `show_info` | `true`  | Show the **More info** button (it only appears when there is info, or for admins). |
| `info_key`  | *(prefix, SOC entity or title)* | Pin the pack the info belongs to, e.g. after renaming entities. Cards with the same `info_key` share their info. |

#### Templates

Labels and values may contain [Home Assistant templates](https://www.home-assistant.io/docs/configuration/templating/). They're rendered by Home Assistant and update live whenever an entity they use changes, for everyone viewing the card:

| Label        | Value |
| ------------ | ----- |
| Cycles       | `{{ states('sensor.bms_master_cycles') }}` |
| Installed    | `{{ relative_time(as_datetime('2022-02-01')) }} ago` |
| Capacity     | `{{ states('sensor.bms_master_capacity_remaining') \| round(0) }} Ah left` |

While editing:

- typing `{{` (or `{%`) closes the block and puts the cursor inside it;
- suggestions appear as you type: template functions (`states`, `state_attr`, `relative_time`, …), filters after `|` (`round`, `default`, `timestamp_custom`, …), entities inside `states('…')` (this pack's own entities first) and attributes inside `state_attr('entity', '…')`. Pick with ↑ / ↓ and Enter or Tab, or click; Esc closes the list;
- each field with a template shows what it renders to right now, including any error.

## Alerts

*Since 2.0.0 (alpha).* The card knows your packs, their entities and the thresholds you've set for its colours, so it can turn them into notifications too. Open the card's editor, go to the **Alerts** tab, switch on **Alerts for this card** and tick where they should go: the Home Assistant app on each phone, any other `notify` service, or a notification in Home Assistant itself.

| Alert | When | Level |
| --- | --- | --- |
| Cell difference | Δ between the highest and lowest cell, for 5 minutes | warning from the card's Δ warning band (default 5 mV), alarm from its red band (15 mV) |
| Cell voltage | any cell above or below what the chemistry allows (LFP 3.60 / 2.90 V, NMC 4.15 / 3.10 V, LTO 2.75 / 1.90 V) | alarm |
| Temperature | the hottest or coldest battery sensor (the MOSFET only with `temp_include_mos`) | warning from the card's amber, alarm from its red; warning below its blue |
| Low SOC | SOC at or below 20 % / 10 % (off by default: a low SOC is often normal at night) | warning / alarm |
| BMS alarm | the pack's alarm entity | alarm |
| Charge / discharge switched off | the BMS turned charging or discharging off | warning |

A threshold left blank follows the card: change the card's Δ or temperature bands and the alerts follow. Each alert covers only what a pack has: no temperature sensors, no temperature alert for that pack.

**How it works.** The card makes one ordinary Home Assistant automation per alert, covering all of the card's packs, named after the card (`Battery Bank · Cell difference`, …). You'll find them under Settings → Automations, and the Alerts tab links to each one. Each automation remembers what it was made from; when the card's config changes (a pack, an entity, a threshold, who to notify) and the dashboard is opened by an admin, the card rewrites the automations that changed and removes the ones you switched off. Nothing is written from the editor's preview, and users who aren't admins never write anything.

- **Alarms as critical notifications:** on the Home Assistant phone app, alarms break through silent mode / do not disturb (iOS critical alert, Android alarm stream). Warnings arrive as normal notifications.
- **Back to normal:** a short message when a warning or alarm clears. A sensor that drops out and comes back doesn't send one.
- **Quiet hours:** hold back warnings at night; alarms always come through.
- **Let me edit it myself in Home Assistant:** per alert. The card makes the automation once and then leaves it alone, so you can change it in Home Assistant's automation editor. An automation with the same id that the card didn't make is never touched either.
- **Remove all alerts of this card:** deletes the card's automations and switches its alerts off. Removing the card from the dashboard doesn't remove its automations; use this button first.

**The bell.** A card with alerts gets a small bell next to its alarm badge: grey while all is quiet, amber or red with a count while an alert is active, with a blue dot while the card is updating its automations. Tap it for each alert's state. Users who aren't admins only see it while something is wrong.

On the **Battery Stacked Pack Card** the alerts are set once for the whole bank (its own **Alerts** tab) and cover every pack; the packs' own Alerts tabs are hidden there.

```yaml
alerts:
  enabled: true
  notify:
    - notify.mobile_app_my_phone
    - persistent_notification
  quiet: true                # warnings not between 22:00 and 07:00
  delta:
    warn_mv: 8               # blank = the card's delta_warn
  soc:
    enabled: true
  switches:
    manual: true             # I'll edit this one myself
```

| Key | Default | Description |
| --- | --- | --- |
| `enabled` | `false` | Alerts on for this card. |
| `notify` | — | Where to: `notify.*` services and / or `persistent_notification`. |
| `critical` | `true` | Alarms as critical notifications on the phone app. |
| `cleared` | `true` | Message when it's back to normal. |
| `quiet`, `quiet_from`, `quiet_to` | `false`, `22:00:00`, `07:00:00` | Quiet hours for warnings. |
| `key` | *(from the title)* | The automations' ids are `bpc_<key>_<alert>`. Set by the editor the first time, so renaming the card later doesn't leave automations behind. |
| `delta` | | `enabled`, `manual`, `warn_mv`, `alarm_mv`, `minutes` (5). |
| `cell_voltage` | | `enabled`, `manual`, `chemistry` (`lfp`, `nmc`, `lto`), `high_v`, `low_v`. |
| `temperature` | | `enabled`, `manual`, `warm`, `hot`, `cold`, in Home Assistant's temperature unit. |
| `soc` | | `enabled` (`false`), `manual`, `warn_pct` (20), `alarm_pct` (10). |
| `bms_alarm`, `switches` | | `enabled`, `manual`. |

## Battery Stacked Pack Card

*Since 1.6.0.* For banks of several packs. With four, eight or sixteen batteries, a full Battery Pack Card for each one takes a lot of scrolling, and on a phone or wall tablet you only ever see one or two of them. This second card shows the whole bank in one card: each pack is drawn as its battery case (− and + terminals, a screen, RUN / ALM lights), stacked in a cabinet, so you see at once which pack is low, out of balance or in alarm. Tap a pack to open its full Battery Pack Card, under its row or in a popup.

![Battery Stacked Pack Card](docs/stacked-pack-card.jpg)

It comes with the same HACS install, nothing extra to download: on a dashboard choose "Add card" and pick **Battery Stacked Pack Card**, next to the regular **Battery Pack Card**. The editor has a **Bank** tab for the options below and one tab per pack, holding the regular Battery Pack Card editor. **+ Add pack** starts from a copy of the last pack, so usually only the name and prefix need changing. With the JK-BMS RS485 add-on, a new stacked card starts with all its packs, and the Bank tab offers to add any you're missing in one go. With the add-on's Multi-Pack mode, one stacked card per `pack_N` with its BMSes as packs fits nicely.

```yaml
type: custom:battery-stacked-pack-card
name: Battery Bank
pack_defaults:          # optional: merged under every pack
  cells: 16
packs:                  # each entry takes every Battery Pack Card option
  - name: Pack 1
    prefix: jk_pack_1
  - name: Pack 2
    prefix: jk_pack_2
entity_soc: sensor.bank_soc          # optional bank totals
entity_current: sensor.bank_current
```

Each pack's screen shows its SOC (with a bar), voltage, current, cell Δ and its warmest temperature, each only when that pack has the entity. The screen is tinted like a cell: green, yellow from `delta_warn`, orange from `delta_bad` (both per pack, default 5 / 15 mV) and red while the pack's alarm is active. The packs with the lowest and highest SOC get a red and green border.

| Option                      | Type    | Default        | Description |
| --------------------------- | ------- | -------------- | ----------- |
| `name`                      | string  | `Battery Bank` | Title. |
| `packs`                     | list    | —              | One Battery Pack Card config per pack. A pack without `name` is called "Pack N". |
| `pack_defaults`             | map     | —              | Options shared by every pack; a pack's own options win. |
| `layout`                    | string  | `grid`         | `grid`: a cabinet with up to `columns` packs per row. `stack`: one column, packs on top of each other. |
| `columns`                   | integer | `4`            | Most packs per row; rows hold fewer when a pack would get narrower than `box_min_width`. |
| `box_min_width`             | integer | `130`          | Narrowest a pack is drawn, in px. With `layout: stack` this is the width of the column (at least 220 px). |
| `detail`                    | string  | `inline`       | `inline`: the pack card opens under the tapped pack's row. `popup`: in a dialog with Prev / Next. |
| `highlight_soc`             | bool    | `true`         | Red border on the lowest and green border on the highest SOC pack. `false` turns both off. In the editor: *Red / green border on lowest / highest SOC pack*. |
| `show_legend`               | bool    | `true`         | Colour legend under the cabinet. |
| `show_power`                | bool    | `false`        | Each pack's power on the left of its name row, green while charging and orange while discharging, in `power_unit`. From the pack's power entity, or voltage × current. A pack (or `pack_defaults`) can set its own `show_power`. |
| `show_bank_display`         | bool    | `true`         | The bank display on top of the cabinet. |
| `bank_display_position`     | string  | `top`          | `top`: the display sits on top of the cabinet. `cabinet`: it takes the cabinet's first slot, the size of a pack, with the SOC ring on the left and voltage, power, current and remaining capacity one per line on the right. Without packs it stays on top. |
| `bank_display_size`         | string  | `full`         | `full`: the JK-style screen. `compact`: a slim strip, always the same shape: the SOC ring on the left, voltage, current, power and remaining capacity 2 × 2 on the right, scaling with the card's width; an alarm gets its own line underneath. |
| `capacity_unit`             | string  | `Ah`           | `Ah` or `kWh`, for the display's Bat- and Rem-Capacity, and for the packs' own cards unless a pack (or `pack_defaults`) sets its own. kWh uses each pack's nominal voltage (see the pack card's `nominal_voltage`). |
| `power_unit`                | string  | `kW`           | The display's power (Pwr), and the packs' with `show_power`: `kW` with 2 decimals, `W` in whole watts, or `auto`: watts while under 1 kW, kW from there on. Handy for small systems, where 85 W would otherwise read 0.08 kW. |
| `entity_soc`                | entity or template | — | Bank SOC, in the ring. Blank: worked out from the packs. |
| `entity_voltage`            | entity or template | — | Bank voltage (Vtg). Blank: the packs' mean. |
| `entity_current`            | entity or template | — | Bank current (Cur). Blank: the packs' sum. |
| `entity_power`              | entity or template | — | Bank power, in W or kW (Pwr). Blank: voltage × current. |
| `entity_capacity_remaining` | entity or template | — | Bank remaining capacity (Rem-Capacity). Blank: the packs' sum. |
| `entity_capacity_total`     | entity or template | — | Bank total capacity (Bat-Capacity). Blank: the packs' sum. |
| `nominal_voltage`           | number  | —              | Voltage used to turn a bank capacity in Ah into kWh (with `capacity_unit: kWh`). Blank: the packs' mean nominal voltage, or without packs the bank voltage. |
| `invert_current`            | bool    | `false`        | Flip the sign of current and power for all packs and for the bank's `entity_current` / `entity_power`, for a BMS that reports charging as negative. A pack (or `pack_defaults`) can still set its own. |
| `temp_include_mos`          | bool    | `false`        | Count the MOSFET sensor in each pack's temperature, the bank display's warmest temperature and the temperature alert. A pack (or `pack_defaults`) can still set its own. |

A pack can also set `show_hardware: false` (in the editor: *Draw the case* on the pack's tab) to be drawn without its terminals, switch, LEDs and ports, just its screen and name. That suits a "virtual" pack, for example one whose entities are the bank totals.

The bank totals show on a **bank display** built into the top of the cabinet, styled after the JK BMS screen: voltage and current on top, the SOC in a ring next to the bank's total and remaining capacity, and below that the highest and lowest cell, the warmest temperature, the power in kW, the alarm state, the number of packs and the charge / discharge switches.

**Display only.** A stacked card without packs shows just the display, from the bank entities you set: handy as one overview of all your stacks together, above cards that each show one stack. In the editor, leave the packs out and fill in the bank totals; set `entity_capacity_total` for Bat-Capacity, since there are no packs to add up. For the rest of the full display there are more bank fields, which the editor shows under *More display values* when the card has no packs:

| Option               | Type                | Description |
| -------------------- | ------------------- | ----------- |
| `entity_cell_max`    | entity or template  | Highest cell voltage (Max.Cell), in V or mV. |
| `entity_cell_min`    | entity or template  | Lowest cell voltage (Min.Cell), in V or mV. |
| `entity_temperature` | entity or template  | Temperature (Temp). |
| `entity_alarm`       | entity or template  | Alarm: `on`, `true`, a non-zero number or a warning text shows **Alarm** in red; off, `0` or `Normal` shows **Normal**. |
| `entity_pack_count`  | entity or template  | Number of packs (Packs). |
| `entity_charge`      | entity or template  | Charge switch (CHG): `ON` / `OFF`. |
| `entity_discharge`   | entity or template  | Discharge switch (DCH): `ON` / `OFF`. |

On a card with packs these are worked out from the packs; set them anyway and they take priority, like the bank totals.

Everything you don't set is worked out from the packs where that adds up: voltage is the packs' mean (they're in parallel), current and capacities are their sums, SOC is weighted by capacity, cells and temperature are the extremes over all packs. Alarm is red when any pack is in alarm, and CHG / DCH show `ON`, `OFF`, or for example `7/8` when one pack has its switch off. The ring is green above 50 %, orange above 20 % and red below, like the packs' bars. Turn the display off with `show_bank_display: false`.

Each total takes an entity or, like every entity setting of the pack card, a [template](#templates-instead-of-entities) (press **{ }** next to the field in the editor). That way a stack can show its own totals, for example the remaining capacity of just the three packs on one shelf:

```yaml
entity_capacity_remaining: >-
  {{ (states('sensor.shelf_pack_1_capacity_remaining') | float(0)
    + states('sensor.shelf_pack_2_capacity_remaining') | float(0)
    + states('sensor.shelf_pack_3_capacity_remaining') | float(0)) | round(0) }}
```

A template that returns a plain number gets the value's unit and decimals (`%`, `V`, `A`, `W`, `Ah`); anything else, such as `1,234 Ah`, is shown as it is. Clicking a value opens its entity, or the first entity its template reads. The alarm badge in the header only shows when at least one pack has an alarm entity.

If the card says an older Battery Pack Card is loaded, the browser loads a second copy of `battery-pack-card.js` (an old `/local/…` resource, or one bundled with an integration) that registered first. Remove it so only the HACS copy loads, then reload.

## Conventions

- **Charge / discharge direction:** derived from the **current** sensor, not power. Many BMS integrations report power as an unsigned magnitude, so the card uses current's sign: positive current = charging (energy into the battery), negative = discharging. Make sure `entity_current` points at a signed sensor. Charging shown as discharging? Your BMS counts the other way round: set `invert_current: true`.
- **Cell colouring:** cells are tinted by their offset from the pack's average voltage — by default green ≤ 2 mV, yellow ≤ 5, orange ≤ 10, red beyond. The bands are configurable, see [Cell colouring thresholds](#cell-colouring-thresholds). The lowest and highest cells get a red and green halo respectively (reversed with `max_cell_red: true`).
- **Click-to-detail:** every visible element (battery, stat tile, pill, individual cell, temperature tile, alarm badge) opens HA's standard entity-detail dialog.
- **Read-only:** the card never writes to the BMS. All `number.*` and `switch.*` settings entities are deliberately ignored. The only thing it ever writes is its own alert automations, when you switch alerts on.

## License

MIT.
