# awesome-adafruit-qualia

EspHub projects and firmware examples for Adafruit Qualia ESP32 series.

## Supported Boards

| Board ID | Model | SoC | Flash | PSRAM |
|---|---|---|---|---|
| `adafruit/qualia-esp32-s3-rgb-666` | Adafruit Qualia ESP32-S3 RGB-666 | `esp32s3` | 16 MB (Quad) | Octal |

## Projects

| Slug | Name | Boards | EspHub Project ID |
|---|---|---|---|
| `chip-info` | Qualia ESP32-S3 RGB-666 Chip Info | `adafruit/qualia-esp32-s3-rgb-666` | `25623a76-c8cf-409b-9940-abdbd48f0745` |

## Local Validation & Build

```bash
npm run validate
npm test
python3 scripts/build.py --all --out dist
```

## Return to EspHub Bootloader

Hold the listed button while powering on the board. Keep it pressed until the application samples it at startup.

| Board | Button |
|---|---|
| `adafruit/qualia-esp32-s3-rgb-666` | UP |

For an in-app **Return to EspHub Bootloader** action, include `eh_agent.h` and call `eh_enter_bootloader()` after `eh_agent_start()` succeeds. The device restarts on success. If the call returns an error, report it in the application.
