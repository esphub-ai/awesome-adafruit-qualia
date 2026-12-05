# awesome-adafruit-qualia

EspHub projects and firmware examples for Adafruit Qualia ESP32 series.

## On EspHub

[EspHub](https://esphub.ai) gives coding agents such as Claude Code, Codex, and Cursor MCP tools to build, wirelessly OTA-flash, roll back, and remotely access ESP32 boards.

- **Board pages:** [Adafruit Qualia ESP32-S3 RGB-666](https://esphub.ai/boards/adafruit/qualia-esp32-s3-rgb-666)
- **Browse:** [All Adafruit boards](https://esphub.ai/boards/adafruit) · [All ESP32 boards](https://esphub.ai/boards) · [All projects](https://esphub.ai/projects)

## Supported Boards

| Board ID | Model | SoC | Flash | PSRAM |
|---|---|---|---|---|
| `adafruit/qualia-esp32-s3-rgb-666` | Adafruit Qualia ESP32-S3 RGB-666 | `esp32s3` | 16 MB (Quad) | Octal |

## Projects

| Slug | Name | Boards | EspHub Project ID |
|---|---|---|---|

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
