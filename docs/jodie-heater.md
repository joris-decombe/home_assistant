# Jodie's heater

A **Goldair Platinum GPPH710** (1000 W electronic inverter panel heater with
Wi-Fi) in Jodie's room. Inside it are two chips: the heater's own controller
(buttons, display, thermostat) and a Tuya Wi-Fi module that talks to the
network. Home Assistant controls it locally, with no cloud, through
**Tuya Local** (`make-all/tuya-local`, HACS custom repository).

| What | Value |
|---|---|
| HA entity | `climate.heater_jodie` (plus `light.heater_jodie_display`, `lock.heater_jodie_child_lock`, `time.heater_jodie_timer`, `sensor.heater_jodie_power_level`, `binary_sensor.heater_jodie_problem`) |
| Tuya Local entry | "Heater Jodie", device config `goldair_gpph_heater.yaml` |
| Address | `192.168.168.54`, TCP 6668, protocol **3.3** (MAC `50:02:91:65:32:2d`) |
| Device ID | `2245045250029165322d` |
| Cloud account | Smart Life, device "Chambre Jodie (GPPH SERIES)" |
| Plug | Tapo P110M "Jodie's Heater" (`switch.jodies_room_jodies_heater`, live watts in `sensor.jodies_room_jodies_heater_current_consumption`), added 1 Dec 2026, in front of the heater |
| Automations | `config/packages/jodie_heater.yaml`: off from 07:00 (retrying every 5 minutes; at 07:10 the plug is cut if it still isn't off), plug off by day (07:00-17:00), display off at 20:30, watchdog reload after 15 min unavailable, power cycles (below) |
| Manual | [Goldair Electronic Inverter Panel Heater with WiFi (Mitre 10 NZ)](https://ccapi.mitre10.co.nz/medias/sys_master/root/hb1/hea/9155343876126/297127_ItemAssem/297127-ItemAssem.pdf) |
| Warranty | 3 years, Goldair NZ 0800 232 633 |

Smart Life is only needed to pair the heater and fetch its key. Day to day,
HA talks to it directly, so the app can be uninstalled. Never **remove** the
heater in the app: that resets it and changes its key.

## Symptoms and causes

| What you see | Most likely cause | Fix |
|---|---|---|
| Entity unavailable, entry `setup_retry` "tuya-local device offline", log error **901** "Unable to Connect" | Heater unplugged, off at the wall, or off the Wi-Fi | `tuya_probe.py scan`; check the heater has power |
| Entry offline, log error **904** "Unexpected Payload", heater pings fine | **Local key changed** (it was re-paired or reset) | [Re-key](#re-key-after-a-re-pair) |
| Entities stay **unknown**, log error **900** "json obj data unvalid" | Key is right, but the Wi-Fi module has no state from the heater yet (seen after power-up and resets) | Press any button on the heater once |
| Heater "ignores" commands, target stuck at **5 °C** | Preset **away** (Goldair's anti-freeze, AF), which holds 5 °C; switching back to comfort keeps 5 °C as the target | Set comfort and a real target, on the heater or in HA |
| Commands acknowledged but nothing happens, same state reported (22 Nov, 1 Dec 2026) | Not fully explained; a power cycle at the wall cleared it. HA's state can stay frozen for hours **without** going unavailable | Power-cycle the plug (below), or switch off at the wall for 30 s |
| Entry loads and unloads every few seconds after changing its options | Tuya Local bug (see below) | `tuya_local_entry.py disable`, then `enable` |
| Smart Life can't control it either | Not a hardware fault by itself: the same three causes above apply to the app | As above |

An acknowledgement from the heater isn't proof that it acted: the Wi-Fi
module echoes commands. Check the heater's display.

## The plug

A P110M in front of the heater (KLAP, works with HA's TP-Link integration).
Cutting its power is the one thing that clears the stalls. After a cycle the
heater boots **off**, and HA reconnects by itself (1 Dec 2026: no button
press needed; before that, two entry reloads and a button press did not
help). It also whines when it is off but powered, so by day the plug is off.

- **By day:** `jodie_heater_plug_off_by_day` cuts it 2 minutes after the
  heater is off between 07:00 and 17:00 (also at 07:10 and at HA start);
  `jodie_heater_plug_on_in_the_evening` restores it at 17:00 (and at HA start
  after 17:00 or before 07:00). It only cuts after heat → off, so switching
  the plug on by day doesn't cut it again. The heater is unavailable all day
  on purpose; the watchdog only runs while the plug is on.
- **To use it by day:** the dashboards show a "Turn on Jodie's heater" tile
  while the heater is unavailable. It runs `script.jodie_heater_turn_on`:
  plug on, wait (up to 4 min) for HA to reconnect, then heat.
- **7:10:** if the heater still isn't `off`, `jodie_heater_morning_check`
  cuts the plug and notifies `mobile_app_plop` (7:30 until 4 December 2026,
  when HA's link froze on `heat` and the plug was cut by hand at 7:15).
- **`script.jodie_heater_power_cycle`:** plug off, 30 s, on, notify. Called
  by `jodie_heater_ghost_heat` (HA says `off`, but the plug reads over 100 W
  for 10 minutes; at most every 2 h) and `jodie_heater_unreachable_cycle`
  (unavailable or unknown for 45 minutes with the plug on).
- Untested end to end when written: none of these has fired for real yet.

## Tools

Both scripts are in `scripts/`. Neither prints the local key.

**`tuya_probe.py`** runs inside the HA container on the Pi and reads the
device ID, address and key from Tuya Local's entry:

```bash
ssh -i ~/.ssh/ha-rpi -p 22222 root@192.168.168.68 'docker exec -i homeassistant python3 - scan' < scripts/tuya_probe.py
```

- `scan`: what answers on port 6668 across the LAN, and the heater's UDP
  broadcast (version and device ID). It **stops broadcasting while HA holds
  a connection**, so "no broadcast" is normal when the entry is loaded.
- `history [DAYS]`: the heater's state changes from HA's database (read-only):
  target, room, preset, power level, and whether a user or an automation
  caused them. This settled the 5 °C question in a minute.
- `status`: one status query.
- `listen [SECS]`: holds a connection open and prints every change the
  heater reports while you press its buttons. Proves that the two chips talk.

`status` and `listen` compete with HA, because the heater accepts only one
connection at a time. Disable the entry first and enable it afterwards.

**`tuya_local_entry.py`** runs on this PC (token from `HASS_TOKEN` or
`.claude/settings.local.json`):

```bash
uv run --with websockets scripts/tuya_local_entry.py disable
uv run --with websockets scripts/tuya_local_entry.py enable
uv run --with websockets --with "qrcode[pil]" scripts/tuya_local_entry.py rekey [--user-code CODE]
```

## Re-key after a re-pair

Each pairing in Smart Life (including after a Wi-Fi reset) gives the heater
a new local key, while the device ID stays the same. To put the new key in
HA without recreating the entry (entity IDs and automations stay the same):

1. Run `tuya_local_entry.py rekey`. It starts a Tuya Local config flow in
   cloud mode, picks the heater from the account, reads the key from the
   flow's last form, aborts that flow and saves the key through the
   existing entry's options flow (protocol 3.3). The options flow tests the
   connection, so a bad key saves nothing.
2. If Tuya Local isn't logged in to the cloud any more, the script asks for
   `--user-code`: in Smart Life, **Me → ⚙ Settings → Account and Security →
   User Code**. It then writes `tuya_login_qr.png`: scan it with Smart
   Life's scanner, confirm the login, and press Enter. The login lasts a
   while (it was still valid a few hours later on 26 November) but not
   forever.
3. The script then disables and re-enables the entry to stop the reload
   loop that changing options causes.
4. If the entities stay unknown, press a button on the heater.

Pairing it again from scratch: hold the heater's **WiFi button for 5
seconds** until the Wi-Fi light flashes fast, then Smart Life → Add device,
on the 2.4 GHz network.

## Tuya Local quirks seen here

- **Reload loop.** `async_setup_entry` calls `entry.add_update_listener(...)`
  on every setup and never removes it. After an options change the entry
  reloaded every few seconds for minutes, with several connections at once
  hammering the heater (errors 901, entities flipping unavailable/unknown).
  Disabling and re-enabling the entry stopped it; an HA restart would too.
- **Error 900 counts as reachable.** For devices that never answer status
  queries, Tuya Local treats error 900 as "online, no data". So with an empty
  Wi-Fi module the entry loads fine and the entities stay unknown, with
  nothing in the log at the default level.
- **Protocol auto** cycles through versions and saves the one it finds,
  which is an options change: keep the entry pinned to **3.3**. The 3.22
  ("device22") variant times out on this heater.
- **Debug logging**: `logger.set_level` with
  `custom_components.tuya_local: debug` (and `tinytuya: debug` for the raw
  messages). It's very chatty on the Pi: set it back to `warning` after.

## Data points

From `goldair_gpph_heater.yaml`:

| dp | Meaning | Values |
|---|---|---|
| 1 | Power | `true` = heat, `false` = off |
| 2 | Target °C | 5–35 (comfort), 5–21 (eco), fixed 5 (anti-freeze) |
| 3 | Room °C | |
| 4 | Preset | `C` comfort, `ECO` eco, `AF` anti-freeze (HA: away) |
| 6 | Child lock | |
| 12 | Fault bits | 0 = no fault |
| 101 | Power level | `1`–`5`, `stop` |
| 102 | Timer | minutes |
| 104 | Display | |
| 105 | Power mode | `auto`, `user` (fixed level from dp 101), `stop` |
| 106 | Eco target °C | 5–21 |

## History

- **21–22 November 2026:** HA lost it for 11 hours ("Unable to Connect"
  every 10 minutes until a restart), which is why the watchdog exists. Then
  it acknowledged every command but acted on none, until it was switched
  off at the wall.
- **25 November, 07:46:** off the network (unplugged), around the internet
  outage.
- **26 November:** plugged back in, it looked dead, in HA and in Smart Life,
  even after several Wi-Fi resets and re-pairs. It wasn't broken:
  1. The re-pairs had changed its key (error 904). Fetched through Tuya
     Local's cloud flow and set on the entry.
  2. It came back in anti-freeze mode at manual power level 1, so 5 °C.
  3. Its Wi-Fi module had no state until a button was pressed (error 900).
  After a button press, a direct connection got its full state, it
  reported button changes live, and HA's 21 °C showed on its display.
  HA's history showed HA never set anti-freeze or 5 °C.
- **1 December 2026:** HA's state froze at 20:29 the night before (no
  updates, still `heat`, never unavailable), so the 07:00-07:25 off commands
  did nothing; the heater was left on. After a wall power cycle it came back
  on its own, `off`, 19 °C comfort. A reload and the `status` probe had given
  only error 902 (timeout) while it was frozen. Looking at the history, HA's
  traffic is light (one connection, a few commands), so it isn't what crashes
  the Wi-Fi module; the 26 November reload loop and probing it by hand are
  the exceptions. The plug was added the same day.
- **1–2 December 2026:** the heater ran fine all night (its power level kept
  changing, its plug was on). What "lost control over HA" was the Pi running
  out of memory: the kernel's OOM killer killed HA core at 21:25 on 1 Dec
  (Cloudflared first) and at 05:41 on 2 Dec (HA's python, 400 MB resident,
  with 374 MB of the 768 MB zram swap in use), and the Supervisor restarted
  it. Look in `journalctl --no-pager | grep -i oom` on the host. The log
  before each kill is full of Tapo Control updates taking over 10 s
  (`camera.*_sd_stream_direct`, the hubs' sirens): the likely hog (live view disabled on 2 Dec: see `docs/tapo-cameras.md`).
- Its display switch is `light.heater_jodie_display` (a tile on the Climate
  views). It turns off at 20:30, and 30 s after the heater starts heating
  between 20:30 and 07:00.
