# Installation via HACS

> Diyanet Prayer Times is an unofficial, community-made integration. It is not affiliated with Diyanet İşleri Başkanlığı.

This guide installs **Diyanet Prayer Times** through [HACS](https://hacs.xyz) (Home Assistant Community Store), so you can install and update it from the Home Assistant UI without copying files.

## Requirements

- Home Assistant **2025.2** or newer (the logo in *Devices & services* needs a recent version; verified on 2026.9)
- **HACS** installed in Home Assistant. If you do not have it yet, follow <https://hacs.xyz/docs/use/download/download/> first.

## 1. Add this repository to HACS

The integration is not in the default HACS list, so add it once as a *custom repository*:

1. In Home Assistant, open **HACS** in the sidebar.
2. Click the **⋮** menu (top right) → **Custom repositories**.
3. Fill in:
   - **Repository:**
     ```
     https://github.com/DurakovicM/ha-diyanet-prayer-times
     ```
   - **Type:** `Integration`
4. Click **Add**, then close the dialog.

## 2. Download the integration

1. In HACS, search for **Diyanet Prayer Times** and open it.
2. Click **Download** (bottom right) and confirm the latest version.
3. **Restart Home Assistant:** *Settings → System → ⋮ → Restart Home Assistant*.

## 3. Add your city

1. Go to *Settings → Devices & services → **+ Add integration***.
2. Search for **Diyanet Prayer Times**.
3. Select your **country**, **state / province** and **city / district**.
4. Choose the **language** (English, Bosanski, Deutsch, Nederlands, Türkçe or Automatic) and check the **time zone** of the location.
5. Click **Submit**. A device for your city appears with all sensors.

You can change the language, time zone and the prayers that trigger the ezan later under *Diyanet Prayer Times → **Configure***.

## Updating

When a new version is released, HACS shows it as an update in *Settings → Updates* (and in HACS). Click **Update**, then restart Home Assistant.

## Troubleshooting

| Problem | Solution |
|---|---|
| *Diyanet Prayer Times* is not found in HACS | Check that the custom repository was added with type **Integration** and the exact URL above. In HACS use ⋮ → **Reload**. |
| Not found under *Add integration* | Restart Home Assistant after downloading, then reload the browser (Ctrl+F5 / Cmd+Shift+R). |
| New version installed but nothing changed | Restart Home Assistant and reload the browser. Check *HACS → Diyanet Prayer Times* shows the new version as installed. |
| Logo not shown | Update Home Assistant to a recent version (verified on 2026.9); reload the browser with Ctrl+F5 / Cmd+Shift+R. |
| "Could not reach the prayer times data source" | Temporary problem with the data source; try again later. Existing installations keep working from their 32-day cache. |

## Removing

1. *Settings → Devices & services → Diyanet Prayer Times → ⋮ → Delete*.
2. *HACS → Diyanet Prayer Times → ⋮ → Remove*, then restart Home Assistant.
