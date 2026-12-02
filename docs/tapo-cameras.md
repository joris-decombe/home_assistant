# Tapo cameras

Two **Tapo C420** battery cameras, each paired to its own **H200** hub:

| Camera | Hub | Hub IP |
|---|---|---|
| Front Door | Tapo Hub Maison | 192.168.168.57 |
| Garage | Tapo Hub Garage | 192.168.168.97 |

The cameras never talk to the LAN directly: everything goes through the hub,
which keeps the recordings on its microSD card. The hubs expose only TCP 443
(control API) and 8800 (TP-Link's own media protocol). There is no RTSP or
ONVIF, so Frigate, go2rtc and the generic camera integrations can't use them.

Everything runs on the Pi, inside Home Assistant:

| What | How |
|---|---|
| Live video | **Tapo: Cameras Control** (HACS, `tapo_control`) "direct streams" over port 8800 |
| Motion / person / vehicle events | **tapo_events** (this repo), polling the hub's event timeline |
| Recordings | **tapo_events**, copying each detection clip from the hub to `/media/tapo` |
| Controls (floodlight, detection, privacy, LED; the sirens are left off the dashboards) | Tapo Control |

The core **TP-Link** integration entries for the two hubs are *disabled*
(not deleted): Tapo Control covers the same controls, and both polling a hub
at once made it answer `INTERNAL_QUERY_ERROR`. The plugs stay on core TP-Link.

## Tapo Control

Installed from HACS. Each hub was added with its IP and the Tapo **cloud
password** (the hubs only accept `admin` + cloud password). This also needs
*Third-Party Compatibility* on in the Tapo app (Me → Tapo Lab). The password
lives only in that config entry (`.storage/core.config_entries` on the Pi).

Setup choices: motion sensor, webhooks, time sync and "Use Stream from Home
Assistant" all **off**. They are ONVIF/RTSP features the hubs don't have.

- Live view: **off since 2 December 2026**: `camera.camera_front_door_sd_stream_direct`
  and `camera.camera_garage_sd_stream_direct` are disabled (see below). They
  were 1280×720, ~13 fps. The Pi 3
  transcodes it to MJPEG with ffmpeg, about one core while someone watches. The
  HD entities (2560×1440) work but are too heavy for the Pi, and their
  background still-image refresh took over 10 s every few minutes, so both
  `camera.camera_*_hd_stream_direct` are disabled (October 2026). Opening a stream wakes the camera, which costs battery, so the
  dashboards only start it on tap.
- Its own media sync and "Tapo: Recordings" media browser **don't work** with
  H200 hubs. They start with `searchDateWithVideo`, which the H200 never
  answers (10 s timeout). Media sync is switched off; its storage path points
  to `/media/tapo/.tapo_control/<hub>` so nothing lands in the Media panel.
- Battery: `sensor.camera_*_battery_2` (the `_2` because the disabled core
  TP-Link entities still hold the plain names).

## tapo_events

`config/custom_components/tapo_events/`, a small integration with no settings.
It finds the hub cameras through Tapo Control's runtime data and reuses its
connections, so it has no credentials of its own. Everything it reads comes
from the hub's storage, so it never wakes a camera.

Entities, per camera (`camera_front_door`, `camera_garage`):

- `event.*_detection`: fires `person`, `vehicle`, `motion` or `other` for each
  new detection. Attributes: `detections`, `start`, `end`, `duration`,
  `delay` (seconds from the detection's start to HA seeing it) and the raw
  `alarm_type` / `events_1`. Use it for automations and notifications.
- `binary_sensor.*_motion`, `*_person`, `*_vehicle`: on from the moment an
  event is seen until 30 s after it ends.
- `image.*_last_event`: a frame from the latest downloaded clip. Attributes:
  `detection` and `clip` (its path under My media).

How it works:

- Every 10 s it calls `searchDetectionList` for the last 10 minutes (about
  0.2 s per hub). Events already on the timeline at startup are not replayed.
- Event codes, as seen on these C420s (and matching
  [Tapo Control #1445](https://github.com/JurajNyiri/HomeAssistant-Tapo-Control/issues/1445)):
  `alarm_type` 2 = motion, 6 = person, 8 = vehicle; `events_1` is a bitmask of
  everything seen (2 motion, 32 person, 128 vehicle). Pets are on but haven't
  triggered yet: when one does, it shows as `other`, with the raw codes in the
  event's attributes. Add the code to `const.py`.
- Clips: after each event, and every 10 minutes, it lists the day's
  recordings and downloads the missing detection clips (timed recordings are
  skipped). The hub serves a clip about a minute after it ends. It uses the
  realtime "playback" request (the H200 returns nothing for the fast
  "download" one), saves the raw MPEG-TS plus the G.711 audio, then runs
  ffmpeg asynchronously to make an MP4 (video copied, audio to AAC) and a
  960 px thumbnail.
- The first run after a restart backfills 7 days; later runs check today and
  yesterday. A download keeps the Pi busy (pytapo decrypts in Python) for
  roughly the clip's length.

Files: `/media/tapo/<camera>/<YYYY-MM-DD>/<HH-MM-SS> <detection>.mp4`, with
thumbnails in a hidden `.thumbs/` next to them. Browse them in **Media → My
media → tapo**. Local copies older than 7 days are deleted. Nothing is ever
deleted from the hubs, which keep their own loop recording.

`/media` is **excluded from the automatic backups** (only `share` and `ssl`
folders are included), so clips never reach Cloudflare R2.

Deploy changes like a package, then restart (HA doesn't reload Python
modules):

```bash
cd config/custom_components && tar cf - tapo_events | ssh -i ~/.ssh/ha-rpi -p 22222 root@192.168.168.68 'cd /mnt/data/supervisor/homeassistant/custom_components && tar xf - && sync'
```

Debug logs: call `logger.set_level` with `custom_components.tapo_events: debug`.
pytapo's own debug output is routed there during downloads.

**One login per hub.** The H200 keeps one session per account. Tapo Control
logs in twice per hub, once as the hub and once as its camera, so each login
logged the other out (`-40401` in its debug log). With `tapo_events` polling
every 10 s, the hub's own entities (siren, LED…) kept going unavailable: 8
session errors in 3 minutes, against 0 with `tapo_events` paused. On discovery,
`tapo_events` therefore points the camera controller's `transport` at the hub
controller's, so both share one login (camera requests are only wrapped in
`controlChild`). Media sessions (live view, clips) authenticate separately on
port 8800 and aren't affected.

It depends on Tapo Control's internals (`hass.data["tapo_control"][entry_id]
["childDevices"][i]["controller"]` and pytapo's `transport`), so check it after
Tapo Control updates.

Tapo Control also treats the hubs as battery-powered, so it refreshes their own
entities only every 10 minutes.

The garage hub is two Deco Wi-Fi hops away, so its logins and requests are
slower than the house hub's.

## Dashboards

- Wall phone: **Cameras** view (`config/dashboards/wall_phone.yaml`).
- Overview: **Security** view, with the detection settings too.

Both show `image.*_last_event` with a play button that opens the SD live
stream in a dialog, plus a 24 h logbook of the `event.*_detection` entities.
The "Clips" tiles open the camera's folder in the Media panel.

## Disabled: out of memory (20 November 2026)

**State:** the `tapo_events` config entry ("Tapo hub camera events",
`01M53JADTAJH0SEN6X8JSJ29BR`) is disabled, by user, since 21:52 on
20 November 2026. While it's off, no clips are copied to `/media/tapo` and the
latest-image entities don't update. The clips already there (about 1,650,
newest 17:54 Front Door and 17:39 Garage that day) stay, and so do the hubs'
own recordings. Tapo Control (live view, controls) is a separate integration
and keeps working.

**Why:** from 20:47 that evening Home Assistant ran out of memory and was
killed (by the kernel, or by the Supervisor watchdog once it stopped
answering) every 5–7 minutes, about 4 minutes after each start: the HA
process reached about 280 MB of RAM plus 570 MB of swap, with the 768 MB of
zram full. After each start, `tapo_events` backfills the whole retention
window (7 days × 2 cameras, about 120 clips a day each) and its recording
sync failed on both cameras with `'result'`. Within a minute of disabling the
entry, swap fell from full (767 MB) to about 540 MB and kept falling, HA held
at about 290 MB, and it stayed up with no restarts. Which part of the sync
holds the memory isn't pinned down yet: pytapo's downloader buffers a clip's
stream in memory, and the backfill lists and syncs every day at start.

Also that evening, `script.public_stats_send`'s saved traces (5.9 MB,
reloaded at every start) were moved aside to
`/config/trace.saved_traces.bak-20261120` and the script now keeps one trace;
that helped but didn't stop the restarts.

**To restore:** Settings → Devices & services → Tapo hub camera events →
⋮ → Enable. Or over the WebSocket API:
`{"type": "config_entries/disable", "entry_id": "01M53JADTAJH0SEN6X8JSJ29BR", "disabled_by": null}`.
Then watch memory for 10 minutes (`free -m` and `docker stats homeassistant`
over host SSH): if swap climbs back to full, disable it again.

**Before turning it back on for good**, make the start cheaper: backfill a
day or two instead of the whole retention window, one camera at a time, and
stop after a failed sync instead of retrying it at every start; and check
that a download streams to disk rather than holding the clip in memory.

## Disabled: live view (2 December 2026)

**State:** both `camera.camera_*_sd_stream_direct` entities are disabled in the
entity registry (by user), so there is no live video anywhere, and the dashboards'
camera pictures (the latest-clip frame) no longer have a play button. Tapo Control
itself, the battery sensors, the sirens and the hubs stay.

**Why:** the Pi ran out of memory twice that night (21:25 on 1 Dec and 05:41 on
2 Dec) and the kernel killed Home Assistant core (about 400 MB resident, swap
half full). Before each kill the log was full of Tapo Control entity updates
taking over 10 s (`camera.*_sd_stream_direct` 133 times in 14 hours, plus the
hubs' sirens). It isn't proven that the streams are the cause: watch for
whether the OOM kills stop (`journalctl --no-pager | grep -i oom` on the host).

**Restore:** Settings → Devices → each camera → enable its SD stream entity
(or `config/entity_registry/update` with `disabled_by: null`), then put the
`Live` play-circle element back in the dashboards' picture-elements cards
(`tap_action: more-info` on the entity; see git history). If the kills continue
with live view off, the next suspects are the hubs' siren entities and the
Tapo Control update interval.

**Also disabled, 2 December 2026, 23:00:** the two hubs' sirens
(`siren.tapo_hub_garage_siren`, `siren.tapo_hub_maison_siren`), the other
Tapo Control entities whose updates took over 10 s every minute and aren't on
any dashboard. The cameras' own sirens stay.

**Why the Cloudflare tunnel dropped:** it isn't a tunnel fault. The kernel's
OOM killer picks Cloudflared first (the Supervisor gives add-ons
`oom_score_adj` 200), so it died at 12:52, 14:14 and 22:02 on 2 Dec, and
the Supervisor's watchdog restarts it within seconds; while the Pi is
thrashing swap it can take minutes to reconnect (Cloudflare shows 1033 or
502 meanwhile). Fixing the memory pressure fixes the tunnel.

## Disabled: Tapo Control (2 December 2026, 23:10)

**State:** both Tapo Control config entries (the Front Door hub `192.168.168.57`
and the Garage hub `.97`) are disabled, by user, along with the unused
integrations Google Cast, Thread, Radio Browser, IPP (the HP printer) and
Analytics. Nothing from the cameras is in Home Assistant now: no battery
levels, switches or settings, and the dashboards' **Cameras** tab and its
alert badges show nothing (they weren't updating anyway since `tapo_events`
and the streams were off). The hubs and cameras keep recording to their SD
cards and the Tapo app works as before.

**Why:** the Pi's memory (see the sections above). Tapo Control was the
biggest integration that no longer did much.

**Backup:** a manual backup, "Before disabling Tapo Control and unused
integrations (2026-12-02)" (137 MB, on `hassio.local` and the R2 bucket), holds
the working Tapo Control setup, including the hubs' login. Manual backups
aren't rotated like the automatic ones; keep it if you move to a bigger Pi.
On a new Pi, restore it (or just re-add the hubs with their IP and the Tapo
cloud password; Third-Party Compatibility must be on in the Tapo app) and
enable the entries again, then the stream and siren entities if you want them.

**Re-enable:** Settings → Devices & services → each disabled integration →
Enable. The dashboards (`config/dashboards/*.yaml`) still contain the Cameras
tab, so they work again by themselves.
