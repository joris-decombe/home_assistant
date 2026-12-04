# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is (and isn't)

Configuration, scripts and docs for a Home Assistant install. **The repo is not
the live config.** Home Assistant OS runs on a **Raspberry Pi 3** at
`192.168.168.68` (port 8123, DHCP-reserved). Changes reach it only by being pushed
or copied (see below). Most of HA's state lives on the Pi and is managed through
the UI or API, not in this repo: `.storage/`, integrations and UI helpers.

- `vm/` is from the earlier Hyper-V VM setup. The VM `HomeAssistant` is kept,
  shut down, as a fallback (`AutomaticStartAction` = Nothing).
- `config/configuration.yaml` and `docker-compose.yml` are leftovers from a
  scratch Docker container (port 8124). The Pi's real `configuration.yaml`
  differs: it loads `packages/`, has the recorder tuning and lists a trimmed
  `default_config` (see Pi 3 constraints). Edit it on the Pi.
- `config/dashboards/overview.yaml` is the source of truth for the main
  Overview dashboard (pushed with no `url_path`). Its wind chart is a copy of
  the wall phone's: change `wall_phone.yaml` first, then copy it across (its
  Home headline is the phone's older one, with the clock in it).
  `config/dashboards/ipad.yaml` (`ipad-home`, the kitchen iPad, see
  `docs/ipad.md`) and the wall phone share one design in three columns and
  one. The 12 h wind chart and the Solar charging, Quakes, Cameras and Kids
  views start on the wall phone; the Home layout and the Climate, Energy,
  Music and System views start on the iPad. Change the source, then copy.

## Pull requests

**Every change to this repo goes through a pull request.** Work on a branch,
commit, push it and open a PR against `main` (`gh pr create`); never commit
straight to `main`, and don't leave finished work on a local branch. That
holds for small changes, doc-only changes, and changes already pushed to the
Pi: the PR is how the repo catches up with what runs there.

Before copying a package or dashboard to the Pi, diff the Pi's copy against
your branch. If it has changes your branch lacks, another branch put them
there: build on that branch (or merge it) rather than overwrite them. On 3
December 2026 an unmerged branch's `jodie_heater.yaml` replaced PR #50's on
the Pi and its heater-display trigger was lost.

## Pushing changes to the Pi

**Dashboards** (storage-mode Lovelace, pushed over the WebSocket API):
```bash
HASS_TOKEN=... uv run --with pyyaml --with websockets scripts/push_dashboard.py config/dashboards/wall_phone.yaml wall-phone
```
Pass the dashboard's `url_path` (e.g. `wall-phone`). Without one it pushes to the
main **Overview** dashboard, which is only right for
`config/dashboards/overview.yaml`. It creates the dashboard if it doesn't exist
(an optional third argument sets its sidebar icon, e.g. `mdi:tablet`).

**Packages** (`config/packages/*.yaml` → `/config/packages/` on the Pi, loaded by
`homeassistant: packages: !include_dir_named packages`): copy the file over host
SSH, run `sync`, validate, then reload (no restart needed for templates or scripts):
```bash
ssh -i ~/.ssh/ha-rpi -p 22222 root@192.168.168.68 'cat > /mnt/data/supervisor/homeassistant/packages/wall_phone.yaml && sync' < config/packages/wall_phone.yaml
# then POST /api/config/core/check_config, and /api/services/template/reload (and script/reload)
```
On the HAOS host, `/config` is `/mnt/data/supervisor/homeassistant`.

**Custom integrations** (`config/custom_components/<name>/` →
`/config/custom_components/`): tar them over the same SSH, `sync`, then restart
HA. A config entry reload doesn't re-import changed Python modules.

**HTTP settings** (proxy, IP bans) are **not** read from YAML on this HA version:
they live in `.storage/http`. Change them with the WebSocket call
`http/config/configure` (stores them as *pending* and restarts HA), then
`http/config/promote` before `revert_at`, or HA reverts them. See
`docs/remote-access.md`.

## Talking to HA

- The long-lived token and host are in `.claude/settings.local.json` (gitignored).
  Read the token from there and never print it. That file's `npx` MCP entry is
  unused: the `homeassistant` MCP server is HA's built-in one over HTTPS
  (`claude mcp add`, local scope), behind a Cloudflare Access service token. See
  `docs/remote-access.md`.
- Use the WebSocket API (`/api/websocket`) for registries, config entries, energy
  prefs, HACS (`hacs/repository/download`, once its entry is enabled) and
  Lovelace. Supervisor endpoints
  (add-ons, backups, `/core/restart`) go through WebSocket `supervisor/api`.
  REST `/api/hassio/*` returns 401 with this token.
- `POST /api/template` is the quickest way to check dashboard Jinja.
- Restarts take 3–5 minutes on the Pi 3. Poll `/api/config` until `state` is `RUNNING`.

## Pi 3 constraints

1 GB RAM. It boots from the SD card, and the data partition (`/mnt/data`: HA
config, add-ons and database) is **on the SD card again**
(`mmcblk0p8`). From 2026-10-16 it lived on a 480 GB SSD (HPE VK0480GD) on a
VIA USB-SATA adapter (no enclosure), moved with Supervisor's
`os/datadisk/move`. On 2026-11-07 the SSD stopped being seen: the adapter
enumerates (`2109:0700`) but reports a 0-byte "VirtualDisk", on the Pi and on
a Windows PC alike, so the adapter or the SSD has failed. HAOS mounts the
partition labelled `hassos-data` and waits forever if there is none; the SD
card's old copy (`hassos-data-old`) was relabelled with `e2label` and restored
from the R2 backup of 2026-11-06 03:30. Before plugging the SSD back in,
relabel one of the two, or HAOS finds two data disks.

**Memory.** HA needs about 500 MB of swap. On the SD card that froze the whole
Pi within minutes (even SSH), so since 2026-11-07:
- Swap is **zram** (768 MB, zstd, in compressed RAM), set up at boot by
  `/etc/udev/rules.d/99-zram-swap.rules` (its `swapon` goes through
  `systemd-run`: udev workers aren't allowed that syscall, and swap silently
  stays off). Check with `swapon --show`. The SD swapfile is off
  (`SWAPSIZE=0` in `/etc/default/haos-swapfile`), and
  `/etc/sysctl.d/99-zram-swap.conf` sets `vm.swappiness = 100` (HAOS's
  default of 1 drops file cache and re-reads it from the card instead). If
  memory runs out, the kernel kills HA and the Supervisor restarts it. Never put
  swap back on the card.
- The Pi's `configuration.yaml` lists `default_config`'s integrations itself,
  minus bluetooth, cloud, go2rtc, assist_pipeline, usage_prediction, usb and
  homeassistant_alerts. `stream` stays (Tapo Control needs it) and so does
  `conversation` (the MCP server needs it).
- **Out-of-memory kills** (21:25 on 1 Dec, 05:41 on 2 Dec 2026) took HA core
  down twice with swap half full; see `docs/jodie-heater.md` (History). The
  Tapo Control camera streams were the suspect: **live view is disabled**
  (`docs/tapo-cameras.md`).
- Disabled entities (4 December 2026, unused, for SD writes): every Tapo
  plug's `_voltage` and `_current` sensor, `sensor.ipad_pressure`, and
  Alpha ESS's `poll_tick_count` and `last_full_poll`. The plugs report every
  5 s: those 17 made about 95,000 of the recorder's 172,000 rows a day.
  Their power (`_current_consumption`) and energy sensors stay.
- Disabled config entries: **HACS** (enable it to install or update cards,
  then disable it again), go2rtc, Apple TV and the Deco router's UPnP, and
  since 2 December 2026 **Tapo Control** (so no camera entities, battery
  levels or Cameras tab; `docs/tapo-cameras.md`), Google Cast, Thread, Radio
  Browser, IPP and Analytics, all for memory. The
  apexcharts card loads from `/local/community/apexcharts-card/`, not
  `/hacsfiles/`, so it works with HACS off.
- Matter Server came back, stopped, with the old SD data.
- The originals are in `/config/backup-memtrim-20261107/`.

The recorder uses `commit_interval: 30` and `purge_keep_days: 7`. **Run `sync`
after writing files**: a power cut once truncated a freshly installed HACS
integration to empty files. The `rpi_power`
"under-voltage" repair is a sticky since-boot flag. One event at power-on is
normal; repeated events while running mean a power problem.

## Security

`docs/security.md` lists what is exposed and how. IPv6 is disabled on the Pi
on purpose (HA had a public address with no host firewall), the `wallphone`
user is local-only, and only Cloudflared auto-updates. Leave these alone
unless that doc says otherwise.

## Backups

Automatic backups: daily at 03:30, keeping 7, encrypted, stored on
`hassio.local` and Cloudflare R2 (bucket `ha-backups`, agent
`cloudflare_r2.01M51F575WQ0ZWVYBWK4NWSR5V`, bucket-scoped token). They're
configured over WebSocket (`backup/config/info`, `backup/config/update`);
`backup/info` shows which agents hold each backup. Google Drive was removed
(integration and OAuth client) in October 2026. Folders included: `share` and
`ssl` only; `/media` is left out on purpose (camera clips). Never print
the encryption key (`backup/config/info` returns it, so filter that call's
output); the owner downloads it from the UI.

## Wall-phone dashboard

`config/dashboards/wall_phone.yaml` (pushed to `wall-phone`) is for a Galaxy
Note 9 in free Fully Kiosk: about a 412×846 CSS viewport, a **non-admin** user
(error cards show no details), and no license (PLUS features add a watermark).
It uses the iPad's South Coast theme with its own crop of the panorama
(`wall-phone-background`), so every view sets `background` as well as
`theme`; keep each view's live line under ~45 characters, or it wraps and
the panorama no longer lines up under it.
`config/packages/wall_phone.yaml` holds its helpers:
- `sensor.hourly_forecast`: 24 h of met.no hourly forecast via
  `weather.get_forecasts`. Excluded from the recorder.
- `select.ceiling_lights` and its scripts: Off / Night / Full for both Yeelight
  ceiling lights.
- `sensor.heat_pumps_today` (named "Heating today": the two heat pumps plus
  Jodie's heater from its plug's daily meter; the entity ID kept its old name).
- `sensor.home_battery`: the Alpha ESS charge level, with a templated name
  ("Charging 1.9 kW", "Discharging 640 W", "Battery idle") and icon, so the
  Battery sensor card on both Home views shows the rate too.
- `sensor.car_charger`: the Evnex charger's state in words ("Charging 7.2 kW",
  "Paused by car", "Waiting to charge", "Unplugged"), for the Car section.
  The Car section's *Charge now* switch is the one charger control on it:
  `switch.car_charge_now`, a template switch over Evnex's (which only flips
  once the cloud confirms) through `script.car_charge_now_on`/`_off`. Those
  retry up to three times, a minute apart, because Evnex's cloud sometimes
  times out, each request in its own `script.car_charge_now_send` (a
  `ReadTimeout` isn't caught by `continue_on_error`). A second tap within
  5 s is ignored, after one iPad tap toggled it twice.
- **Press feedback:** slow controls (ceiling lights, Charge now, music moods,
  Yoto cards) go through a script that waits until the device has changed,
  and their entity shows an hourglass (`mdi:timer-sand`) or "Starting…"
  while it runs (`script.music_mood_1..3`, `script.yoto_play`, the ceiling
  scripts). Dashboards call those scripts, not the device actions.

Its **Kids** view has Jodie's Yoto player, one-tap story, podcast and radio
tiles (`media_player.play_media` with `yoto://card/<id>`, IDs from the
player's media browser), and dropdowns for multi-card Yoto Club series
(BrainBots, Dinosaurs…): template selects in `config/packages/yoto.yaml`
whose state stays unknown, so picking a card always plays it. Its **Music** view plays Spotify on the Sonos speakers (TV
Room Beam = living room, Dining Room, Hallway). `config/packages/music.yaml`
holds one `input_boolean.music_*` per room. Its automation groups the chosen
speakers (debounced 1 s), and `sensor.music_speaker` names the group's
coordinator, which picks the player card that shows. Spotify music is chosen
from the player's media browser (Sonos → pimooss), or from three **mood**
tiles that change with the time of day (`sensor.music_moods`: morning Jazz ·
Piano · Kids, daytime Focus · Upbeat · Acoustic, evening Dinner · Jazz · Kids,
night Wind down · Piano · Synthwave). Each mood is a pool of playlists in that
sensor's `catalogue` attribute, rotated by `input_text.music_rotation` and
played shuffled by `script.music_play_mood` (through
`script.music_play_playlist`: Spotify URIs that Sonos plays itself) in the
rooms switched on, else the dining room; `sensor.music_mood_1..3` show the
playlist each plays next. `number.music_volume` is one volume for the group
playing (the speakers' average; setting it moves each by the same amount).
The switches don't follow grouping done in the Sonos app or in HA's own
group dialog.

The wind chart is `custom:apexcharts-card` (HACS). Its `EVAL:` label formatters
index `sensor.hourly_forecast` by point order. You can't log in to HA from the
browser tool, so test card changes in a local page: serve the card JS and a fake
`hass` object at 412 px. After installing a HACS card, the phone needs a reload.
HACS is disabled to save memory: enable its entry to install or update a card,
point the card's dashboard resource at `/local/community/…`, then disable HACS
again.

## Kitchen iPad

An iPad 9th gen (1080×810 CSS in landscape) in the companion app's kiosk
mode, as the local-only, non-admin `ipad` user, on `ipad-home`. Its theme is
**South Coast** (`config/themes/south_coast.yaml`, with SVG pictures in
`config/www/ipad/` from `scripts/coast_svg.py`); the theme's 16 px column gaps
are what make three columns fit. `config/packages/ipad.yaml` drives brightness
and the screensaver by phase of day (awake from 05:10 on weekdays) through `notify.mobile_app_ipad`
(`kiosk_*` messages, which only reach the app in the foreground), and will
charge it from `switch.ipad_charger` between 40 and 60% once that plug
exists. Details and the iPad's own settings: `docs/ipad.md`.
The first plug bought for it, a P110(AU) at `.98`, has TPAP firmware, which
python-kasa (HA's TP-Link integration) can't control yet. It now runs the
Christmas tree ("Sapin P110") on a schedule in the Tapo app, outside HA. On
2 December 2026 it was replaced by a P110M at `.101`, which HA discovered
but could only add with the Tapo login (the first try got 403 at handshake1).
Once added it gets renamed so its switch is `switch.ipad_charger`. The other
Tapo plugs are P110M (KLAP) and work.

## Devices and integrations worth knowing

- **Mitsubishi heat pumps:** ECHONETLite (HACS), local. Hall `.63`, Living room
  `.84`, Dining room `.89`. Living room and Dining room report lifetime kWh only
  (no live watts); Hall reports none. Approximate power comes from `derivative`
  helpers, and daily kWh from `utility_meter` helpers, all created in the UI.
- **Jodie's heater:** a Goldair GPPH710 panel heater, `climate.heater_jodie`,
  on **Tuya Local** (`make-all/tuya-local`, a HACS custom repository), local
  at `.54`, protocol 3.3 (keep it pinned, not auto). It reports no power or
  energy. `config/packages/jodie_heater.yaml` turns it off from 07:00,
  retrying every 5 minutes (and after an HA restart); at 07:10 it
  cuts its plug and notifies `mobile_app_plop` if it's still not off, and,
  if it's on, its display off at 20:30; its watchdog reloads the entry after
  15 minutes unavailable. Since 1 December 2026 it sits behind a **P110M
  plug** (`switch.jodies_room_jodies_heater`, live watts): its state can
  freeze for hours without going unavailable, and only cutting its power
  clears that (it boots off, HA reconnects by itself). The plug is **off by
  day** (07:00-17:00, once the heater is off; it whines when off but
  powered), and is power-cycled (`script.jodie_heater_power_cycle`) when HA
  sees it off but drawing over 100 W, or loses it for 45 minutes with the
  plug on. The dashboards show a "Turn on Jodie's heater" tile while it is
  unavailable (`script.jodie_heater_turn_on`: plug on, wait for HA to
  reconnect, heat). **`docs/jodie-heater.md`** is the troubleshooting guide:
  symptoms by error code, `scripts/tuya_probe.py` (status, live listen, LAN
  scan, HA history, run in the HA container) and
  `scripts/tuya_local_entry.py` (re-key after a re-pair, disable/enable).
  In short: every Smart Life re-pair changes its local key (error 904);
  after a reset it can come back in anti-freeze (5 °C) and with an empty
  Wi-Fi module (error 900, entities unknown) until a button on it is
  pressed; changing the entry's options sets off a reload loop that
  disable/enable stops. On 26 November 2026 all three together made it look
  dead, in Smart Life too; it wasn't. Smart Life isn't needed to run it, but
  never *remove* the heater in it (that resets it and changes the key). It
  sits with the heat pumps on all three dashboards (no header badge:
  removed on request).
- **Earthquakes:** GeoNet NZ Quakes (core, set up in the UI: 300 km, MMI 3+,
  the last 7 days) makes one `geo_location` entity per quake, for the
  **Quakes** tab on all three dashboards. `config/packages/earthquakes.yaml`
  polls GeoNet's measured intensity every minute: `sensor.wellington_shaking`
  is the second-highest MMI among the ~36 strong-motion sensors within 15 km
  in the last hour, and `binary_sensor.wellington_earthquake` (MMI 3+) shows
  an alert card at the top of each Home view.
- **Swimming:** `config/packages/swimming.yaml` reads LAWA's "Can I swim
  here?" pages (no API) for Island Bay's and Oriental Bay's three sites each,
  every 30 minutes, into `sensor.lawa_*` (`risk|label|when|warning`) and one
  word per bay (`sensor.swimming_island_bay`, `sensor.swimming_oriental_bay`:
  Swim, Caution, Don't swim, No data). Tiles under Weather on the wall phone
  and the iPad, coloured by state.
- **Xiaomi Home** (official, HACS) on the **Singapore** server: Mi Home's New
  Zealand region lives there. The China server only held stale devices.
  LAN control is on (options flow, network card `enu1u1`, LAN subscription
  on, since 22 November 2026), but it only covers the Mi fan and the Hub 2:
  the Yeelight lamps and the vacuum aren't supported, and central hub mode
  is China-only. Everything else still goes through the cloud.
- **Alpha ESS** (solar and battery, in the basement), **Evnex** EV charger, and
  TP-Link/Tapo plugs. The Energy dashboard's devices and their live `stat_rate`
  power sensors feed the `power-sankey` cards.
  `config/packages/car_solar_charging.yaml` charges the car first and the
  home battery after: it turns on the charger's *Charge now* when solar is
  in surplus and the battery is 15 points above
  `sensor.car_charging_battery_floor`, or 98% at most
  (`binary_sensor.solar_surplus`). It turns it back off after 2 minutes
  over 500 W of grid import, or when the battery reaches that floor: how
  low it can go and still refill before the sun drops below the house's use
  (it counts only the sun above 1 kW; aiming for sunset stopped the car too
  early and exported the refill). The floor is never below **35%**: the
  battery stops discharging at about 31–32% by itself, so the old 30% floor
  never fired and a session ran into the grid until the import stop (27
  November 2026). It switches Charge now through the same retrying scripts
  as the dashboards, and rechecks a failed stop every 5 minutes. The user chose car first knowing it costs some
  evening import (~0.7 kWh a day) for an earlier charge: starting at 98%
  already caught nearly all the export. It and `sensor.solar_left_today`
  share a fitted sun curve × met.no's hourly conditions (factors measured
  against the panels in November 2026), no solar forecast integration.
  `input_boolean.car_solar_charging`
  marks a session it started, so it never stops a Charge now turned on by hand;
  only an Evnex off lasting 20 minutes (or a tap) ends it, as Evnex's switch
  reads off for 5-10 minutes whenever its cloud times out. A Charge now
  turned off by hand holds solar charging off
  (`input_boolean.car_solar_charging_held`, "Solar paused" on the
  dashboards, tap to resume) until the car is unplugged or 04:00.
  Its three automations were off from 13 to 26 November 2026 to try the
  Evnex charger's own solar diversion, which only charges once the home
  battery is full; they're back on. Charge now overrides that diversion
  (the connector goes from `suspended_evse` to charging, or `suspended_ev`
  if the car itself declines).
  All three dashboards have a **Solar charging** tab for it (wall phone
  first, then copied; the chart's dashed estimate repeats the package's solar
  curve in JS, so change both together).
- **Public solar page:** `config/packages/public_stats.yaml` sends each
  finished day, hour by hour, to `https://power.dx2-66.com/push` (the Worker
  `dx2-66-power` in the dx2-66 repo), all from the recorder's long-term
  statistics through `recorder.get_statistics`. `script.public_stats_send`
  runs at 00:40 for yesterday and the 2 days before (yesterday is replaced,
  older days only gain hours the page doesn't have, or better estimates), then
  hourly and at start until yesterday has gone through whole
  (`input_text.public_stats_pushed`). Run it by hand with a bigger `days`
  (14 at most); the Pi's statistics start on 15 October 2026. A gap in the
  statistics ends with one hour holding what piled up: the script spreads it
  back and marks those hours estimated. Alpha ESS's counters reset at
  midnight, so a catch-up only covers its own day, and the car's charging in a
  gap comes from Evnex's sessions. `docs/power-page.md` has the rules, how to
  fix a wrong day on the page, and the 17-19 November 2026 freeze. Every tag
  in the payload template trims whitespace (`{%-`) and hours travel as
  compact lists, or 40+ days overrun HA's 256 KB template output. The page
  shows daily totals and an average day's solar, never hourly house use or
  live readings, so it doesn't show when anyone is home.
  Since 21 November 2026 `alpha_ess_backfill` (see Alpha ESS below) fills
  Alpha ESS's missed and frozen hours from the cloud within the hour, so
  the spreading is left for gaps the cloud can't fill.
  `sensor.car_roof_power` splits the charger's power minute by minute (the
  car took at most what the house imported; the rest came from the roof),
  integrated into `sensor.car_energy_from_the_roof`, whose hourly statistics
  are the car-from-roof sent. Its one credential, `public_stats_push_auth` in
  the Pi's `secrets.yaml`, can only replace today's or yesterday's hours, and
  on older days fill missing hours or replace an estimate with an estimate.
- **Yoto** (core integration, cloud, found by DHCP): one player, "Jodie", in
  Jodie's room (`media_player.jodie`, battery, headphones, and day/night-mode
  volume, colour and brightness controls). **Spotify** (core, OAuth): the
  Premium account `pimooss` as `media_player.spotify_pimooss`. Added in
  October 2026.
- **Robot vacuum:** Roborock gen 1 (`rockrobo.vacuum.v1`) on Xiaomi Home,
  `vacuum.rockrobo_sg_64457686_v1`. Its MIoT spec has no fault code, only
  status "Error" (state `error`). `config/packages/vacuum.yaml` resumes it once
  per run after a mid-clean error (usually a false "main brush blocked") and
  notifies `mobile_app_plop` if it stops again.
- **Alpha ESS** (HACS v0.8.5, cloud) gets stuck if its API is down when HA
  starts: it loads with no inverters and never polls again.
  `config/packages/alpha_ess.yaml` reloads the entry when the battery charge
  sensor has been unavailable for 15 minutes (at most every 15 minutes, so
  it recovers soon after an internet outage ends). Hours HA misses are
  filled afterwards by **`alpha_ess_backfill`** (`config/custom_components/`,
  service `alpha_ess_backfill.run`, hourly at :20 from the same package): the
  inverter keeps recording while offline and uploads later, so the cloud's
  per-minute readings (`getOneDayPowerBySn`) give the real shape of the gap.
  Gaps are missing hours and **frozen** hours (Alpha ESS can keep its last
  values for days instead of going unavailable; an hour where
  `instantaneous_load` didn't move at all counts as frozen). It spreads the
  catch-up hour's energy over the gap along the readings (sums after the gap
  stay as they were), or uses the cloud's energy when the catch-up is clearly
  short (a daily meter that reset during the gap), moving later sums by the
  difference, and writes power means too. It uses the Alpha ESS entry's own
  AppID and secret. `dry_run: true` shows what it would do; `start`/`end`
  (at most 7 days) refill a range, for older gaps or to redo a fill. Runs
  stay small for the Pi: `hours` is at most 168 (a 35-day run took over 30 s
  and pushed it into swap). Filled on 21 November 2026: 18–22 October, 6–7
  November, 17–19 November (frozen for 48 h, then missing; HA had lost 33 kWh
  of solar) and that morning's outage; each day came within ~5% of the
  inverter's daily counters. Upstream fixes
  this in 0.9.0; wait for the stable release, as the betas change how charge
  schedules are written.
  Its developer app on `https://open.alphaess.com` has an **IP allowlist**:
  calls from any other public IP get error **6009** ("The request timestamp
  is not within the validity period"; a real clock error is 6006). After an
  ISP or router change, add the new egress IP there, then reload the entry.
  Find it from the Pi with
  `docker exec homeassistant python3 -c "import urllib.request;print(urllib.request.urlopen('https://1.1.1.1/cdn-cgi/trace').read().decode())"`
  (the `ip=` line). Since 2026-11-19 the allowlist also holds the egress IP
  of the ISP-outage stopgap (see the user's `ics-outage-router` notes).
- The user wants Alpha ESS controls **read-only** on dashboards (no
  tap-to-control on its switches or numbers).
- **Tapo cameras:** two C420 battery cameras behind H200 hubs (`.57` house,
  `.97` garage); no RTSP or ONVIF. Live view and controls come from **Tapo
  Control** (HACS). Events and clips come from **`tapo_events`**
  (`config/custom_components/`), which reuses Tapo Control's connections and
  copies detection clips to `/media/tapo`, keeping 7 days. The core TP-Link
  entries for the hubs are disabled on purpose (both on one hub caused
  errors). Never print or store the Tapo password outside HA. See
  `docs/tapo-cameras.md`.
  **`tapo_events` is disabled since 20 November 2026, 21:52** (config entry
  "Tapo hub camera events", disabled by user): from 20:47 HA ran out of memory
  and restarted every 5–7 minutes, and within a minute of disabling it swap
  fell from full and HA stayed up. Clips and the latest-image entities stop
  while it's off; Tapo Control (live view) is untouched. How to restore it,
  and what to fix first: `docs/tapo-cameras.md`, "Disabled: out of memory".
- **Remote access:** `https://home.dx2-66.com` via the Cloudflared add-on, behind
  Cloudflare Access. See `docs/remote-access.md`. Local `http://192.168.168.68:8123`
  stays the address for the wall phone, MCP and the Xiaomi sign-in.
  After a long internet outage the Supervisor gives up restarting the add-on
  (state "error"); `config/packages/cloudflared.yaml` starts it again once
  `binary_sensor.cloudflared_running` has been off for 10 minutes.

## Raspberry Pi image builder

`rpi/` builds a verified HAOS image with network and SSH settings preloaded
(details in `rpi/README.md`):
```bash
docker build -t haos-rpi-builder rpi
docker run --rm -v "${PWD}/rpi:/work" --env-file rpi/image.env haos-rpi-builder
```

There are no tests, linters or build steps for the rest of the repo.
