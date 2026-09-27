# Use cases

Ideas for what you can do with **Diyanet Prayer Times** in Home Assistant. Entity names below use `istanbul` as the city; replace it with yours (see *Settings → Entities*).

> This is an unofficial, community-made integration, not affiliated with Diyanet İşleri Başkanlığı.

---

## 🔊 Alexa plays the ezan at your local prayer times

Your Echo plays the ezan (azan) at the prayer times for your own city, following Diyanet's published timetable and including summer/winter time changes.

**How it works:** `binary_sensor.istanbul_ezan` turns on for one minute at each selected prayer time. Alexa sees it as a motion sensor, so an Alexa routine can start the ezan.

1. *Settings → Voice assistants → Alexa*: expose `binary_sensor.istanbul_ezan` (with Home Assistant Cloud, enable *state reporting*).
2. "Alexa, discover devices".
3. Alexa app → *Routines → +*
   - **When:** Smart Home → *Call to prayer* → detects motion
   - **Alexa will:** Music & Podcasts → your ezan recording (or an ezan skill)
   - **From:** the Echo that should play it

## 🗣️ "Alexa, turn off Azan" / "Alexa, turn on Azan"

Switch the ezan on or off with your voice, e.g. when you have guests, are sleeping, or are away.

1. *Settings → Voice assistants → Alexa*: expose `switch.istanbul_ezan_active`.
2. In the Alexa app, rename that device to **Azan** (and rename the ezan motion sensor to something else, e.g. *Azan trigger*, so the names don't clash).
3. Now say:
   - **"Alexa, turn off Azan"**: the ezan will not play until you turn it on again.
   - **"Alexa, turn on Azan"**: the ezan plays again at the selected prayers.

Prefer to say *"Alexa, disable Azan"*? Create an Alexa routine with **When:** Voice → *"disable azan"* and **Alexa will:** Smart Home → *Azan* → turn off (and a second routine for *"enable azan"*).

The switch remembers its position after a Home Assistant restart.

## ⏰ Choose which prayers play the ezan

Maybe you only want the ezan at Akşam and Yatsı, or not at Sabah (Imsak) because everyone is asleep.

*Settings → Devices & services → Diyanet Prayer Times → **Configure** → Call to prayer at*: tick only the prayers you want (Dawn/Imsak, Noon, Afternoon, Sunset, Night). The other prayers never trigger the ezan.

## 🏠 Ezan only when someone is home

An automation that turns the ezan off when everyone leaves and on again when someone comes home:

```yaml
triggers:
  - trigger: state
    entity_id: zone.home
actions:
  - action: "switch.turn_{{ 'on' if states('zone.home') | int > 0 else 'off' }}"
    target:
      entity_id: switch.istanbul_ezan_active
```

## 📺 Pause the TV during the ezan

```yaml
triggers:
  - trigger: state
    entity_id: binary_sensor.istanbul_ezan
    to: "on"
actions:
  - action: media_player.media_pause
    target:
      entity_id: media_player.living_room_tv
```

## 📱 Phone reminder before a prayer

A notification 10 minutes before Akşam:

```yaml
triggers:
  - trigger: time
    at:
      entity_id: sensor.istanbul_maghrib
      offset: "-00:10:00"
actions:
  - action: notify.mobile_app_phone
    data:
      message: "Akşam in 10 minutes"
```

## 🌙 Ramadan: sahur alarm and iftar, only during Ramadan

`binary_sensor.istanbul_ramadan` is on during Ramadan (per Diyanet's Hijri calendar), so these automations only run in Ramadan:

```yaml
triggers:
  - trigger: time
    at:
      entity_id: sensor.istanbul_imsak
      offset: "-00:45:00"
conditions:
  - condition: state
    entity_id: binary_sensor.istanbul_ramadan
    state: "on"
actions:
  - action: notify.mobile_app_phone
    data:
      message: >-
        Sahur! Day {{ state_attr('binary_sensor.istanbul_ramadan', 'day') }} of Ramadan,
        Imsak at {{ states('sensor.istanbul_imsak_time') }}
```

- **Iftar:** same idea at Akşam (`sensor.istanbul_maghrib`): turn on the dining room lights and send "Iftar time!".

## ⏳ Countdown to Ramadan

`sensor.istanbul_days_until_ramadan` shows the number of days until Ramadan (0 during Ramadan). Put it on the dashboard, or get a reminder a week before:

```yaml
triggers:
  - trigger: numeric_state
    entity_id: sensor.istanbul_days_until_ramadan
    below: 8
actions:
  - action: notify.mobile_app_phone
    data:
      message: "Ramadan starts in {{ states('sensor.istanbul_days_until_ramadan') }} days"
```

More than a month ahead the start date is an estimate (±1 day); about a month before, it switches to Diyanet's exact date.

## 🕌 Kandil nights and Eid

`sensor.istanbul_religious_day` shows today's religious day (e.g. *Kadir Gecesi*, *Berat Kandili*, *Ramazan Bayramı 1. gün*) and the next one in its attributes. Examples:

- Notify the family on the morning of a Kandil or Bayram.
- Turn on decorative lights on Eid:

```yaml
triggers:
  - trigger: state
    entity_id: sensor.istanbul_religious_day
conditions:
  - condition: template
    value_template: "{{ state_attr('sensor.istanbul_religious_day', 'key') in ['eid_al_fitr', 'eid_al_adha'] }}"
actions:
  - action: light.turn_on
    target:
      entity_id: light.garden
```

## 💡 Lights at prayer times

- Turn on a soft light in the prayer room at every prayer (trigger on `binary_sensor.istanbul_ezan` turning on).
- Switch the outdoor lights on at Akşam instead of a fixed time; it follows the season automatically.

## 🖥️ Today's times on your dashboard

The `_time` sensors show the exact times (e.g. `05:23`) on any card, and **Next prayer** shows e.g. `Sunset 19:03`:

```yaml
type: entities
title: Prayer times
entities:
  - sensor.istanbul_next_prayer_time
  - sensor.istanbul_imsak_time
  - sensor.istanbul_sunrise_time
  - sensor.istanbul_dhuhr_time
  - sensor.istanbul_asr_time
  - sensor.istanbul_maghrib_time
  - sensor.istanbul_isha_time
  - sensor.istanbul_hijri_date
```

The Hijri date sensor shows today's date with the moon phase picture.

## 🌍 Your language

Names and the Hijri date are available in English, Bosanski, Deutsch, Nederlands and Türkçe. Choose the language for this integration only under **Configure**, independent of Home Assistant's own language.

## 👨‍👩‍👧 Family in another city or country

Add the integration again for a second city, e.g. your parents' town in Bosnia or Türkiye, and set that city's **time zone** under *Configure*. Both cities appear as separate devices, each with its own times.
