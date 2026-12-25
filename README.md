# ASUSCTL Power — Omarchy Bar Widget for ASUS Laptops

An Omarchy / Quickshell bar power panel with **hardware battery charge limiting for ASUS laptops** driven by `asusctl` and `asusd`. It replaces Omarchy's generic UPower charge-limit toggle with ASUS-specific presets (**60% / 80% / 100%**) and a **one-shot 100% top-up**, while keeping everything from the built-in Power widget: battery percentage, charge/discharge rate, battery health, 24-hour battery history, last-sleep / S0ix warning, and the system power-profile picker.

Developed and verified on an **ASUS ExpertBook B2502CBA_B2502CBA** (ExpertBook B2 / B2502C series) running Omarchy with kernel 7.3 and `asusctl`/`asusd`.

![ASUSCTL Power panel in the Omarchy bar: battery status, charge limit 80%, 24-hour history, Battery saver presets 60/80/100%, one-shot top-up and power profiles](preview.png)

## Does my ASUS laptop work with this?

This plugin targets **ASUS laptops whose kernel exposes the `asusd` / `asus-nb-wmi` battery charge-control sysfs node and whose `asusd` daemon manages it via `asusctl`**. Almost all modern ASUS notebooks have charge-limit support, including these families and example models:

| ASUS family | Example models (including ASUS CTR / C-series and D-series boards) |
| --- | --- |
| **ExpertBook B / P / C series** (tested) | **B2502CBA / B2502C**, B2502CBA-DH, **B1502CBA / B1502CBA-DH**, B1402CBA, B9403CBA / B9403, B5402, P3545, P1502 |
| **Vivobook / Vivobook D-series** | V3607VU, **Vivobook 15 D1502**, **Vivobook 16 D1603**, X1502, X1605, S1502, S15 |
| **Zenbook / Zenbook Duo / ProArt** | UX3402, UX3405, UM431DA, UX8406, ProArt PX13 / H13 |
| **ROG Zephyrus / Strix / Scar** | Zephyrus G14 GA402, G15 GA503, Strix G16 G614, G635, Scar G18 G834 |
| **TUF Gaming** | F15 FX506, FX706, A15 FA507, A17 FA707 |

If your model has a different ASUS board code (for example an ExpertBook **CTR** / **C** or **D** variant such as `B2502CBA`, `B1502CBA-DH`, `Vivobook D1502`, `D1603`), the definitive check is on your own machine — not the model name:

```sh
# Must exist and return a number between 20 and 100
cat /sys/class/power_supply/BAT0/charge_control_end_threshold

# Must report the current charge limit without an error
asusctl battery info

# `asusctl info` also confirms the asusd daemon is reachable
asusctl info
```

- **Both work:** full support, including the 60/80/100% pills and one-shot top-up.
- **No `BAT0/charge_control_end_threshold` file:** some ASUS laptops name their primary battery `BATT`, `BAT1`, or `BATC`. The charge-limit section automatically hides itself and the rest of the panel (battery stats, history, profiles) still works. You can point the panel at another battery by changing `chargeLimitPath` in `Panel.qml`.
- **`asusctl` fails / `asusd` inactive:** install the `asusctl` package from your distribution's package manager (available in Arch/Omarchy), enable the `asusd` system service to start at boot, and make sure the `asus-nb-wmi` kernel driver is loaded.
- Some Vivobook/ExpertBook firmware only enforces an **80%** cap; requesting 60% may be clamped by the EC, and `asusctl battery limit` accepts 20–100 depending on the model.

## Features

- **Charge limit presets (60% / 80% / 100%)** — sets the persistent ASUS cap through `asusd` (`asusctl battery limit`), which re-applies it after reboot and resume. Runs unprivileged: no root escalation, no Polkit prompt, no custom udev or privileged-access rules.
- **One-shot 100% top-up** — temporarily charges to 100% once (`asusctl battery oneshot 100`) and then returns to your saved base cap; turning it off restores the base cap immediately.
- **Cap marker on the battery bar** — a tick on the progress bar shows the active end threshold.
- **Full built-in power panel** — battery percentage and status, rate, time to full / time left, battery size and health, 24-hour level history with AC-power strip and screen-on time, last-sleep drain and shallow-S0ix warning, and power-saver / balanced / performance profile buttons.
  The history chart reads the hourly tallies Omarchy's built-in battery service writes to `~/.local/state/omarchy/battery/usage.json`, so the 24-hour graph and totals also work in this standalone plugin.
- **Keyboard-first** — arrow keys move between the charge-limit pills, top-up switch, and power profiles; `Enter` activates; `Tab` switches panels; `Esc` closes.
- **Right-click the bar icon** to toggle the percentage label.
- **Translations** — reuses Omarchy's built-in `power.*` strings, so it follows the shell's selected language automatically.
- **IPC** — responds to both `io.github.ghost19960.asusctl-power` and legacy `omarchy.power` targets (`toggle`, `open`, `close`, `togglePercentage`), so existing keybinds and scripts keep working.

## Requirements

- Omarchy with the Quickshell / Quattro shell (`qs.Commons`, `qs.Ui`, `Panel`, `KeyboardPanel`).
- `asusctl` and an active `asusd.service` (ASUS Linux stack), plus a compatible ASUS laptop with `/sys/class/power_supply/BAT0/charge_control_end_threshold`.
- UPower and Omarchy's `omarchy-battery-status`, `omarchy-powerprofiles-list`, `omarchy-powerprofiles-set`.
- No root privileges and no network access are used by this plugin.

## Install

```sh
omarchy plugin add https://github.com/ghost19960/omarchy-asusctl-power.git --enable
```

The plugin ID is `io.github.ghost19960.asusctl-power`. To enable or place it later:

```sh
omarchy plugin enable io.github.ghost19960.asusctl-power right
```

Because this plugin replaces the built-in `omarchy.power` widget, disable the built-in one first if both appear on your bar:

```sh
omarchy plugin disable omarchy.power
```

## Usage

Click the battery icon in the bar to open the panel. Choose a charge cap under **Battery saver**, flip **Charge once to 100%** for a one-time full charge, and pick a power profile below. Right-click the bar icon to show or hide the percentage next to the battery glyph.

## Remove

```sh
omarchy plugin remove io.github.ghost19960.asusctl-power --yes
```

This deletes only the plugin's checkout under `~/.config/omarchy/plugins/`. Your `asusd` charge-limit setting in `/etc/asusd/asusd.conf` is left untouched; you can re-enable the built-in `omarchy.power` with `omarchy plugin enable omarchy.power right`.

## Troubleshooting

| Symptom | Check |
| --- | --- |
| Charge-limit section missing | `cat /sys/class/power_supply/BAT0/charge_control_end_threshold` — your battery may be named `BATT`/`BAT1`/`BATC`, or your model may not expose charge control. |
| "Charge limit failed" in panel | Run `asusctl info` and `asusctl battery info`, confirm the `asusd` service is running, and check that your firmware accepts the chosen preset. |
| Cap resets on reboot | Ensure the `asusd` service is enabled to start at boot; `asusd` persists and re-applies the cap. |
| Battery still charges past cap | Some ASUS models only support 80% (e.g. certain Vivobooks); check `asusctl battery info` vs the sysfs value after a minute. |

## License & credits

MIT — see [LICENSE](LICENSE).

Derived from Omarchy's built-in **Power** plugin (`omarchy.power`, MIT, [omacom/omarchy](https://github.com/omacom/omarchy)); ASUS hardware control relies on the [ASUS Linux / asusctl](https://asus-linux.org/) stack. A CycloneDX [SBOM](sbom.json) lists the source files and runtime dependencies.

**Keywords:** Omarchy plugin, ASUS charge limit, ASUS battery threshold, asusctl, asusd, ASUS ExpertBook B2502CBA, ASUS ExpertBook B1502CBA, ASUS ExpertBook B9403, ASUS Vivobook D1502, ASUS Zenbook, ROG Zephyrus, TUF Gaming, battery health, battery saver, Quickshell, Hyprland, Arch Linux, bar widget, power management.
