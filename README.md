# radar-dash

A self-contained HTML5 radar visualisation dashboard for mmWave sensor streams.
No build tools, no dependencies, no install — one HTML file served anywhere.

Connects via WebSocket, renders up to 3 tracked targets on a polar canvas,
and optionally shows vital-signs data (heart rate, breath rate) when the sensor
provides it.

## Quick start

Serve the file from any static HTTP server and open it in a browser:

```bash
# Python
python3 -m http.server 8080

# Caddy
caddy file-server --listen :8080

# Or just open directly in most browsers
open index.html
```

Point it at your sensor's WebSocket with the `?ws=` URL parameter:

```
http://localhost:8080/?ws=ws://192.168.1.42/ws
```

If no `?ws=` parameter is given, defaults to `ws://<page-host>/ws`.

## WebSocket schema

The dashboard expects one JSON frame per message. All spatial values are in SI units.

```json
{
  "targets": [
    {
      "x":     -0.78,
      "y":      1.71,
      "speed": -0.16,
      "dist":   1.89,
      "angle": -24.5
    }
  ],
  "vitals": {
    "heart_rate":   72.0,
    "breath_rate":  16.5,
    "heart_phase":  1.83,
    "breath_phase": 0.42
  },
  "presence": true
}
```

| Field | Unit | Notes |
|-------|------|-------|
| `targets[].x` | metres | positive = right of sensor |
| `targets[].y` | metres | positive = forward from sensor |
| `targets[].speed` | m/s | positive = approaching, negative = receding |
| `targets[].dist` | metres | Euclidean distance from sensor |
| `targets[].angle` | degrees | from sensor boresight |
| `vitals` | — | entire object is **optional** |
| `vitals.heart_rate` | BPM | |
| `vitals.breath_rate` | BPM | |
| `vitals.heart_phase` | radians | optional |
| `vitals.breath_phase` | radians | optional |
| `presence` | boolean | optional |

The `vitals` card in the UI appears automatically when any frame cont
`vitals` key. It disappears when it's absent. This means the same dashboard
works for both presence-only sensors (LD2450) and vital-signs sensors (MR60BHA2)
without configuration.

## Compatible sensors / daemons

| Sensor | Daemon | Notes |
|--------|--------|-------|
| HLK-LD2450 (24 GHz) | [ld2450-rs](https://github.com/duramson/ld2450-rs) | Position + Doppler; no vitals |
| Seeed MR60BHA2 (60 GHz) | [mr60bha2-rs](https://github.com/duramson/mr60bha2-rs) | Position + vital signs (UART daemon) |
| Seeed MR60BHA2 (60 GHz) | [mr60bha2-esp-fw](https://github.com/duramson/mr60bha2-esp-fw) | Position + vital signs (ESP32 Wi-Fi bridge) |

## Features

- **Polar radar canvas** — configurable range 1–8 m, resizes with window
- **Target trails** — last 40 positions per target, toggleable
- **Velocity arrows** — direction and magnitude from `speed` field
- **Detection zone** — configurable rectangle (width, depth, lateral offset)
- **Vital signs panel** — auto-shown when sensor provides `vitals`
- **Auto-reconnect** — exponential backoff, no page reload needed
- **No build step** — pure HTML + vanilla JS, works as a local file or from any server

## Embedding

radar-dash can be embedded as an `<iframe>` in a larger dashboard:

```html
<iframe src="http://radar-host/radar?ws=ws://sensor-host/ws"
        style="width:100%; height:100%; border:none"></iframe>
```

## License

MIT
