# Kitchen iPad

An iPad 9th generation (`iPad12,1`, 10.2" LCD, iPadOS 26) in landscape in the
kitchen, running the Home Assistant companion app in **kiosk mode** and
showing the **iPad** dashboard (`config/dashboards/ipad.yaml`, url path
`ipad-home`). It's logged in as the local-only, non-admin `ipad` user. Its
CSS viewport is 1080×810, which gives three columns.

## The dashboard

- **Home** fits on one screen: the clock (with the next sunset or sunrise)
  across the top, then weather with the 12 h wind chart and
  the week ahead, live energy, heating, the car, lights, music and the
  vacuum. The badges under the clock only appear when something needs a
  look: someone at the door or in the garage, Jodie's heater on, the vacuum
  stuck, Pi under-voltage. (There are no badges for who's home or low
  batteries: they hid the panorama's whale. System lists the batteries.)
  The music row is the song with − and
  + for the whole group's volume (5% a tap); the Music view has a slider and
  − / + for the group and each room. Section headings open their detail
  tab.
- **Climate**: each heat pump's thermostat with modes and fan, Jodie's
  heater with presets, every room's temperature and humidity with a 24 h
  trend, the standing fan, heat-pump energy per day for two weeks, and two
  days of room temperatures.
- **Energy**: the live power flow, the battery, the Energy dashboard's own
  graphs (pick a day, week or month), and live and daily figures per device.
  Read-only.
- **Solar charging**, **Kids**, **Cameras** and **Quakes** are the wall
  phone's views in three columns; **Music** is split into rooms, player and
  volumes. The wall phone has this design in one column (its Home, Climate,
  Energy, Music and System come from here): see `docs/wall-phone.md`.
- **System**: the iPad's battery, brightness and screen mode (with *Screen off
  now* and *Reload*), every battery-powered device lowest first, backups,
  the Pi's power, the inverter and printer ink.

Each tab opens with its title and one live line (on Home, the clock) over a
panorama of the south coast: Cook Strait and the Kaikōura ranges, the beach,
harakeke in flower and toetoe. Every minute or two something happens in
it: a pod of dolphins leaps, a humpback blows and dives (every few
minutes; breaching about every seven), a crab peeks out of its burrow and
darts to another, and a kiwi forages (more often at night). By day a
pukeko struts along the beach, a pair of tōrea pango (oystercatchers)
probe the wet sand, and a kōtare flies in, perches on a rock and pounces.
They're drawn cute, not realistic: round, with shiny eyes and pink cheeks.
Each is a short SMIL animation that restarts itself after a pause, so
nothing animates in between, and each ends out of sight (under the water,
in a burrow, off the edge) with its opacity frozen at 0, so none can get
stuck on screen. Home is three column sections rather than one
section per topic, because sections side by side line up with the tallest
one, which made it scroll.

The theme is **South Coast**, `config/themes/south_coast.yaml`
(`/config/themes/` on the Pi, then `frontend.reload_themes`): sea teal and
sand with a pōhutukawa-red accent, by day and by night. Its pictures are
`config/www/ipad/coast-{day,night}.svg` (`/config/www/ipad/`, served at
`/local/ipad/`), drawn by `scripts/coast_svg.py`; bump the `?v=` in the theme
after redrawing them. Every view sets `theme: South Coast`, so it only applies
here. It also narrows the gaps between columns: with HA's default 32 px
gaps, three columns need 1088 px, so the old layout only ever showed two.

## Screen and battery

`config/packages/ipad.yaml` drives the screen through the app's remote
commands (`notify.mobile_app_ipad`, message `kiosk_*`):

| Phase (`sensor.ipad_kiosk_phase`) | When | Brightness | Screensaver |
|---|---|---|---|
| day | sun up, someone home | 80% | dim, 80% (stays lit) |
| evening | sunset to 23:00 (midnight on Friday and Saturday) | 40% | dim, 40% (stays lit) |
| night | 23:00 (or midnight) to 06:30 | 20% | blank |
| morning | weekdays 05:10 to 06:30 | 40% | kept off |
| away | Joris and Pauline both out | 35% | blank, at once |
| quake | Wellington shaking (MMI 3+) | 100% | dismissed |

Brightness is only set while the screen is awake (set under the screensaver,
it lights the screen up behind it), so it's applied on waking. It also wakes
the screen when someone comes home (not at night), goes back to Home 30 s
after the screensaver starts, and reloads the page at 04:00.

On weekday mornings (Monday to Friday, public holidays included: there's
no workday sensor) the screen wakes at 05:10 for an early start, and the
package dismisses the screensaver each time it comes up until 06:30.
After that the normal day or evening settings apply.
At night the screen goes black 5 minutes after the camera last saw someone
(`kiosk_show_screensaver`), without waiting for the iPad's own timer, which
counts from the last touch.

An LCD doesn't burn in, so the point is the backlight and heat: a cooler iPad
on a charger ages its battery more slowly. The bigger problem is that the
9th gen has no 80% charge limit (only A16/M-series iPads do), so on a charger
it sits at 100% and the battery will eventually swell.

### Charging from a smart plug

The package keeps the battery between **40 and 60%** from a smart plug whose
switch is **`switch.ipad_charger`**: a lithium battery lasts longest cycling
shallowly around half charge. That's about an hour and a half on battery,
then 40 minutes charging. Every 10 minutes it checks the plug against the battery
(a missed trigger, a plug switched by hand, a power cut). If the battery
stops reporting (unavailable, or unchanged for 6 hours), it charges, so the
iPad never runs flat, and if the plug is on for 20 minutes while the iPad
says *Not Charging*, it notifies `mobile_app_plop`.

If HA is down the plug stays as it is, so give it a backstop in the Tapo
app: a schedule that turns it **on** every day at 03:00. HA turns it back off
at 60%. Without a plug the automation does nothing.

**Update, 2 December 2026:** that plug is now the Christmas tree's ("Sapin
P110", scheduled in the Tapo app), and the iPad has a **P110M** at
`192.168.168.101`. Add it in HA with the Tapo login, then rename it so its
switch is `switch.ipad_charger`; the automation takes over, and the timer
below goes.

The first plug, bought in November 2026, is a **P110(AU)** at
`192.168.168.98`, not a P110M like the others. Its firmware uses TP-Link's
newer **TPAP** encryption, which python-kasa 0.12.0 (HA 2026.11) can't speak
yet ([python-kasa#1590](https://github.com/python-kasa/python-kasa/issues/1590)),
so the TP-Link integration ignores it, and a P110 has no Matter. Turning on
*Third-Party Compatibility* in the Tapo app (Me → Third-Party Services) is
reported to switch a plug back to KLAP; otherwise swap it for a P110M.

Until HA can switch it, the plug runs on a **timer in the Tapo app**: on at
00:00, 03:00, 06:00 and so on, every 3 hours, for 59 minutes. Measured from
20 to 24 November 2026 (at 60% daytime brightness), that kept the battery at
85–100% all day and 95–100% all night, at *Full* for 15–20 minutes of each
window. The iPad used about 10% an hour lit by day and 3% an hour black at
night (the app reports the level in 5% steps), and charged at about 28% an
hour while lit. A timer can't follow the battery, so it can't hold 40–60%:
too much charging ends at 100% every time, too little drifts flat. The
night windows (00:00 and 03:00) only top up a full battery, so drop those
two and the iPad reaches morning at about 70% instead of sitting at 100%.
Leave the daytime windows: at 80% the screen should use about what they
put back (not measured yet). If the level drops under 40% before a window,
make the windows longer.

## Setting up the iPad

1. Home Assistant app → Settings → Companion app → **Kiosk mode**:
   - Enabled, Dashboard **iPad** (so `kiosk_default` returns to it)
   - Keep screen on, Hide sidebar and top bar controls, Hide status bar
   - Auto reload: **Never** (the 04:00 reload covers it)
   - Accept kiosk remote commands: on
   - Screensaver: on, Mode **Dim** (the package switches it to Blank at
     night), Time to start **2 minutes**, **Wake on camera motion** on
2. Settings → Companion app → Sensors → **Camera Motion**: frame rate
   **2 fps** (default 8; plenty for someone walking up, at a quarter of the
   work), threshold 40%, clear delay 15 s. On the same screen, turn on
   **Battery Level** and **Battery State**: while they're off in the app it
   sends them as unavailable, so System shows no battery and the 40–60%
   charging can't work.
3. iPad Settings → Display & Brightness → Appearance **Automatic** (the theme
   goes dark at sunset), **Auto-Brightness** off under Accessibility →
   Display & Text Size (HA sets it), True Tone on.
4. In HA on the iPad (turn kiosk mode off for a moment): Profile → Theme
   **South Coast**, dark mode Auto. The views set the theme themselves; this
   only colours the tab bar to match.
5. Settings → Battery: Low Power Mode stays off (it can pause the app's
   updates).
6. Guided Access (Accessibility) keeps the app in front: triple-click the
   Home button to start it.
