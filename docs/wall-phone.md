# Wall phone (Galaxy Note 9)

An old Galaxy Note 9 on the wall, permanently on the charger, showing the
**Wall Phone** dashboard (`config/dashboards/wall_phone.yaml`). It has the
kitchen iPad's design in one column (see [ipad.md](ipad.md)): the **South
Coast** theme, whose panorama is cropped to the phone's right-hand stretch
of coast (`wall-phone-background`: the sun or moon, the rocks with the
kōtare and a crab, the humpback), and on every tab a title with one live
line. **Home** has the clock, badges only when something needs a look
(someone at the door or in the garage, Jodie's heater on, the vacuum stuck,
Pi under-voltage), then weather and the wind chart, live power, heating,
lights, the car, music (the song with − and + for the group's volume, and
the three moods) and the forecast; each heading opens its tab. **Climate**,
**Energy** (it replaced Power) and **System** (this phone's battery, every
battery-powered device lowest first, backups) come from the iPad. Power
figures are read-only. The **Music** tab picks
which Sonos rooms play Spotify (any mix, or *Everywhere*). The **Kids** tab has
Jodie's Yoto player, one-tap stories, podcasts and radio (Tintin, Yoto Daily…),
and dropdowns for Yoto Club series (BrainBots, Dinosaurs, Solar System…). To
choose anything else, tap a player, then *Browse media*. Their helpers are in
[`config/packages/music.yaml`](../config/packages/music.yaml) and
[`config/packages/yoto.yaml`](../config/packages/yoto.yaml). The **Cameras**
tab shows each Tapo camera's latest clip, with live view on tap (see
[tapo-cameras.md](tapo-cameras.md)). The **Solar charging** tab follows
[`config/packages/car_solar_charging.yaml`](../config/packages/car_solar_charging.yaml):
a checklist of its start conditions (or, mid-session, the battery level it
stops at), today's battery, floor, solar, car and grid with its sessions
shaded and the solar estimate to sunset, and a log of Charge now going on and
off. The iPad and Overview have the same tab.

Push changes to the dashboard with:

```bash
uv run --with pyyaml --with websockets scripts/push_dashboard.py config/dashboards/wall_phone.yaml wall-phone
```

(`HASS_TOKEN` must be set. Always pass `wall-phone`: without it the script
overwrites the main Overview dashboard.)

The wind strip (12 h) and the 24 h chart in Forecast read `sensor.hourly_forecast`, and the Car card
`sensor.car_charger` (Evnex's connector status in plain words), both defined in
[`config/packages/wall_phone.yaml`](../config/packages/wall_phone.yaml). On the
Pi it lives in `/config/packages/`, loaded by `homeassistant: packages:
!include_dir_named packages` in `configuration.yaml`, and the recorder excludes
it. After editing it, copy it to the Pi and reload template entities.

## 1. Home Assistant

1. Reserve **192.168.168.68** for the Pi in the router (Deco app → Advanced →
   Address reservation), so the phone's URL never breaks.
2. Settings → People → **Add person** "Wall Phone", allow login, **not**
   administrator, tick *Can only log in from the local network*.
3. Log in as that user once (step 2.4), then in its profile set
   *Always hide the sidebar* and *Dashboard* → **Wall Phone**.

## 2. Phone

Free setup: Fully Kiosk without a licence, locked in with Android's own app
pinning. Turning on any PLUS feature (Kiosk Mode, screensaver or brightness
schedules, Remote Administration) adds a "Get a License" banner.

1. Install **Fully Kiosk Browser** from the Play Store *before* removing the
   Google account (the Play Store needs it).
2. Remove accounts: Settings → Accounts and backup → Accounts → Google /
   Samsung account → Remove account. Remove them before any factory reset, or
   the reset asks for the old Google login.
3. Fully Kiosk → Settings (everything else off):
   - Web Content → *Start URL*: `http://192.168.168.68:8123/wall-phone/home`
     (`http://` and `:8123` are required; anything else is "connection refused")
   - Device Management → *Keep screen on*, *Launch on boot*
   - Web Auto Reload → *Auto reload on network reconnect*
4. Open the start URL, log in as **Wall Phone**, tick *Keep me logged in*.
5. Pin it: Settings → Biometrics and security → Other security settings →
   **Pin windows** on, with *Ask for PIN before unpinning*; then Recent apps →
   Fully's icon → **Pin this app**. Unpin with Back + Recents held together.
   Pinning does not survive a reboot; re-pin after a power cut.
6. Night: the dashboard's light/dark look no longer depends on Android's dark
   mode (its sunset schedule got stuck). The views set no theme, and
   `wall_phone_theme` in `config/packages/wall_phone_kiosk.yaml` switches HA's
   *default* theme between **South Coast Wall Day** and **Night** at sunrise and
   sunset (`frontend.set_theme`). Keep the Wall Phone user's profile theme on
   the default. This also changes the default theme for anyone else on the
   default theme (the Overview in a browser, say): pick a theme in their
   profile to opt out.
7. After 23:00 the screen goes black 30 s after the last touch and lights up
   again when the kitchen iPad's camera sees movement
   (`binary_sensor.ipad_camera_motion`).

**DJ.** Ask Assist for music (type, or dictate with the keyboard): "play jazz",
"put on peaceful piano", "mets du synthwave", "surprise me". The automation
and script are in [`config/packages/music_dj.yaml`](../config/packages/music_dj.yaml).
It knows the moods and playlists of `sensor.music_moods` and any Sonos
favourite, and plays them in the rooms switched on. Spotify's own AI DJ has no
API and HA can't search Spotify, so artists and songs need a favourite saved
in the Sonos app. Voice needs `assist_pipeline` (left out of the Pi's config
to save memory) and a speech-to-text engine.

Stuck in Fully's settings-less screen: swipe in from the left edge for its menu.

### Battery

A phone that never unplugs will eventually swell its battery. The Note 9's last
update (One UI 2.5) probably lacks Samsung's *Protect battery* 85% cap: look
under Settings → Device care → Battery → ⋮ → Settings. If it's not there,
charge it from a smart plug that HA switches on a schedule (e.g. a few hours on,
a few off) rather than leaving it on 100% all day. Use a 2 A+ charger.

## 3. Devices still to add to HA

The dashboard shows only what HA can control. As of 2026-10-15:

| Device | Status | How to add |
|---|---|---|
| TP-Link/Tapo plugs | In HA | Lampe salon (on the wall phone). Computer, aquarium pump, aquarium light and TV are for consumption only: they're on the Energy dashboard, not the wall phone. |
| EV charger (Evnex) | In HA | **Evnex** (HACS, cloud login). Its lifetime meter and metered power are the Energy dashboard's "EV charger" device (replacing Alpha ESS's unused EV counter), shown on the Energy view. OCPP was installed but never used, and is removed. |
| Mitsubishi heat pumps | In HA | **ECHONETLite** (HACS), fully local: Hall `192.168.168.63`, Living room `.84`, Dining room `.89`. Reserve these IPs in the router; the integration is configured by address. ECHONET Lite is enabled per unit in the Mitsubishi Electric NZ app. Living room and Dining room also report lifetime energy (0.1 kWh steps, no live watts; Hall reports neither): they're in the Energy dashboard, and daily `utility_meter` helpers (created in the UI) feed `sensor.heat_pumps_today`, and `derivative` helpers (1 h window) give an approximate power for the Energy view's flow chart. |
| Xiaomi lights (Mi Home) | In HA | **Xiaomi Home** (Xiaomi's official integration, HACS) on the **Singapore** server: Mi Home's New Zealand region lives there. Ceiling lights (group), both bedside lamps, fan, vacuum, night lights and Bluetooth sensors. An older China-server entry only holds stale copies. |
| Tapo cameras (C420 + H200 hubs) | In HA | **Tapo Control** (HACS) for live view and controls, **tapo_events** (this repo) for events and clips: the **Cameras** view. See [tapo-cameras.md](tapo-cameras.md). |
| Matter lights | Not in HA | Matter has no devices paired on this HA (only an old, stale Tapo plug). Add each light with the HA Companion app → Settings → Devices → *Add Matter device*, or share it from its current app with a pairing code. Wi-Fi Matter devices work as is; Thread ones need a border router. |

The wind chart uses the **ApexCharts card** (HACS, frontend only).

Add each new light or `climate.*` entity as a tile under *Lights* or a new
*Heat pumps* section in `wall_phone.yaml` and push again.

## 4. iPad

The kitchen iPad has its own dashboard, `config/dashboards/ipad.yaml`, in
three columns, with the same package helpers: see [ipad.md](ipad.md). The
two share a design. The wind chart and the Solar charging, Quakes, Cameras
and Kids tabs start here and are copied to the iPad; Climate, Energy, Music
and System start on the iPad and are copied here.
