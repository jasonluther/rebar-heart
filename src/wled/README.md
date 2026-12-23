# WLED Configuration

Presets and settings for running the heart from a Gledopto ESP32 controller with [WLED](https://kno.wled.ge/) 16.0.1, instead of the Raspberry Pi.

- `presets.json`: presets 1-8 approximate the Python animations, 21-29 and 32 are Christmas patterns (29 and 32 light 20 spaced bulbs, like a string of lights), and 10 and 30 are playlists that shuffle each set every 10 minutes. Playlist 31 shuffles the Christmas set every 45 seconds. Presets 41-49 are more holiday patterns, and playlist 50 shuffles them with the Christmas set and preset 7 every 45 seconds. Presets 44 and 46 use a mirrored segment with an offset of 60, so that they rise up both sides from the bottom point.
- `settings.json`: the LED hardware, light, startup, and timer sections of the WLED configuration. The strip has 177 GRB pixels on GPIO 16, with a 6000 mA limit. The heart starts with preset 1 at power-on. Timers start preset 31 at 7:40 AM and preset 40 (off) at 10:30 PM every day, which needs time sync (NTP) and the time zone set on the controller.

The network and security settings are left out on purpose, because this repository is public. `settings.json` is therefore not a full backup: do not load it with WLED's "Restore configuration".

The pendulum presets use a segment offset of 148, the top middle of the heart, so that the swing centers on the bottom point at pixel 59.

## Loading the Presets

This replaces every preset on the controller:

```sh
curl -F "data=@presets.json;filename=/presets.json" http://wheart.local/upload
```
