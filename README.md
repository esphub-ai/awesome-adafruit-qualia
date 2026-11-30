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
