# openHASP — Codebase Guide for AI Assistants

## Project Overview

openHASP is an open-source home automation touchscreen UI firmware. It reimplements HASwitchPlate using the **LVGL v7** graphics library instead of proprietary Nextion/TJC hardware. Devices communicate via **MQTT** and expose a JSON-based page/object model for building touch UIs without writing code.

- **Version**: 0.7.0-rc15
- **License**: MIT
- **Build System**: PlatformIO
- **Primary targets**: ESP32 family, STM32F4/F7, plus desktop (Linux, Windows, macOS)
- **Online docs**: https://www.openhasp.com/

---

## Repository Layout

```
openHASP/
├── src/                    # All application source code
│   ├── hasp/               # Core HASP object/event/attribute engine
│   ├── dev/                # MCU-specific device implementations
│   ├── drv/                # Display and touch controller drivers
│   │   ├── tft/            # TFT display drivers (LovyanGFX, TFT_eSPI, SDL2, …)
│   │   └── touch/          # Touch controller drivers (GT911, FT6336U, CST816, …)
│   ├── font/               # Pre-compiled LVGL font data (Roboto, Noto Sans, …)
│   ├── lang/               # Compile-time i18n string headers (14 locales)
│   ├── sys/
│   │   ├── net/            # WiFi, Ethernet, NTP, WireGuard
│   │   └── svc/            # HTTP, MQTT, OTA, FTP, Telnet, mDNS services
│   ├── hal/                # Hardware Abstraction Layer
│   └── custom/             # User-extensible custom object templates
├── include/                # Global compile-time config headers
│   ├── hasp_conf.h         # Master feature-flag header (read this first)
│   ├── lv_conf.h           # Selects lv_conf_v7.h or lv_conf_v8.h
│   ├── lv_conf_v7.h        # Full LVGL v7 configuration
│   └── user_config_override-template.h  # Copy → user_config_override.h to customise
├── lib/                    # Vendored/modified third-party libraries
├── data/                   # Web UI assets (HTML, JS, CSS, fonts, page JSONs)
├── boards/                 # Board JSON files for partition schemes
├── user_setups/            # Per-device PlatformIO environment .ini files
│   ├── esp32/              # ESP32 board configs
│   ├── esp32s2/            # ESP32-S2 board configs
│   ├── esp32s3/            # ESP32-S3 board configs
│   ├── stm32f4xx/          # STM32F4 board configs
│   ├── stm32f7xx/          # STM32F7 board configs
│   ├── win32/ linux/ darwin/ # Desktop configs
│   └── lcd_config.ini      # Central display config selector (include chain starts here)
├── hal/                    # Additional HAL source (platform-specific)
├── test/                   # Tavern YAML + Robot Framework integration tests
├── tools/                  # Python build/utility scripts
├── .github/workflows/      # CI: build.yaml, build_linux.yaml, release.yml
├── platformio.ini          # Root PlatformIO config + shared env settings
└── platformio_override-template.ini  # Copy → platformio_override.ini to select envs
```

---

## Build System

### PlatformIO

The project uses PlatformIO exclusively. There is **no CMake or Makefile** for the embedded targets.

**Setup for a new board:**
1. Copy `platformio_override-template.ini` → `platformio_override.ini`
2. Uncomment the desired environment(s) in `[override] extra_default_envs`
3. Run `pio run` (or use the PlatformIO IDE extension)

**Key environments** are defined inside `user_setups/`. The `lcd_config.ini` file is the
entry point that resolves which display/touch driver combination to use.

**Common build flags** (set in `platformio.ini [env]`):
| Flag | Default | Purpose |
|------|---------|---------|
| `-Os` | always | Size optimization |
| `CORE_DEBUG_LEVEL` | 0 (silent) | ESP log verbosity |
| `HASP_VER_MAJ/MIN/REV` | 0.7.0-rc15 | Firmware version |
| `HASP_TARGET_ARDUINO` | set per env | Arduino/embedded build |
| `HASP_TARGET_PC` | set per env | Desktop (SDL2/Win32) build |
| `USE_CONFIG_OVERRIDE` | optional | Load `user_config_override.h` |

**Display driver selection** — exactly one must be active per env:
- `LV_HASP_USE_LOVYAN_GFX` → LovyanGFX
- `LV_HASP_USE_TFT_ESPI` → TFT_eSPI
- `LV_HASP_USE_ARDUINOGFX` → Arduino_GFX
- `LV_HASP_USE_SDL` → SDL2 (desktop)
- `LV_HASP_USE_FBDEV` → Linux framebuffer

### Desktop Build (Linux/macOS/Windows)

Desktop targets use SDL2 for rendering and Paho MQTT for networking. They are built with the same PlatformIO environments under `user_setups/linux/`, `user_setups/darwin/`, `user_setups/win32/`. No special setup beyond SDL2 development libraries is required.

---

## Architecture

### Data Flow

```
MQTT broker → hasp_mqtt → dispatch_topic_payload()
                               ↓
                         dispatch_text_line()   (command parsing)
                               ↓
                  hasp_process_obj_attribute()  (attribute writes)
                         or hasp_object_create()
                               ↓
                           LVGL objects
                               ↓
                     LVGL event callbacks → hasp_event.cpp
                               ↓
                       dispatch_state_*() → MQTT publish
```

### Core Modules (`src/hasp/`)

| File | Role |
|------|------|
| `hasp.cpp/h` | Application init/loop, ties everything together |
| `hasp_object.cpp/h` | Object creation, ID lookup, page management |
| `hasp_attribute.cpp/h` | Get/set LVGL object properties via string names |
| `hasp_attribute_helper.h` | Macro helpers for the attribute dispatch table |
| `hasp_dispatch.cpp/h` | Text-command parser; routes topics to handlers |
| `hasp_event.cpp/h` | LVGL → HASP event translation and publishing |
| `hasp_page.cpp/h` | Page list management and page switching |
| `hasp_parser.cpp/h` | JSONL page-definition parser |
| `hasp_font.cpp/h` | Runtime font loading from filesystem |
| `hasp_anim.cpp/h` | LVGL animation wrappers |
| `hasp_style.cpp` | LVGL theme/style helpers |
| `hasp_nvs.cpp/h` | Non-volatile storage (ESP32 NVS) |

### Event Model

`hasp_event_t` (defined in `hasp_dispatch.h`) maps LVGL events to HASP semantics:

```
HASP_EVENT_OFF/ON        — toggle state
HASP_EVENT_UP/DOWN       — directional
HASP_EVENT_RELEASE/HOLD/LONG/LOST/DOUBLE — touch gesture events
HASP_EVENT_OPEN/OPENING/CLOSED/CLOSING/STOP — cover/shutter events
HASP_EVENT_CHANGED       — value changed
```

### Attribute System

`hasp_process_obj_attribute(obj, attr, payload, update)` is the central dispatch for
all object property reads and writes. It maps string attribute names (e.g. `"val"`,
`"bg_color"`, `"text"`) to LVGL API calls. When `update=true` it sets; when `false` it
reads and publishes the current value back over MQTT.

### Configuration System

Runtime configuration is JSON and stored on the filesystem:
- `config.json` — main persisted config (written by `hasp_config.cpp`)
- Pages stored as `pages/page1.jsonl`, `pages/page2.jsonl`, …
- `hasp_conf.h` controls compile-time feature flags; `user_config_override.h` overrides them

---

## Key Conventions

### C/C++ Style

- **Formatter**: `clang-format` with the project's `.clang-format` (LLVM-based, custom)
  - Indent: 4 spaces (no tabs)
  - Column limit: 120
  - Pointer alignment: left (`int* p`)
  - Brace wrapping: K&R for control flow, new line after functions and structs
  - Includes are **not** sorted by clang-format (`SortIncludes: false`)

- **Naming**:
  - Modules use `hasp_` prefix (e.g. `hasp_gui.cpp`)
  - Public functions use `camelCase` with module prefix (e.g. `dispatchSetup`, `haspSetup`)
  - LVGL wrappers use `my_` prefix (e.g. `my_obj_set_tag`)
  - Compile-time flags use `HASP_USE_*` pattern

- **Language standard**: C++11 (`-std=gnu++11` typical for Arduino)

- **Platform guards**: Use `#if HASP_TARGET_ARDUINO` / `#if HASP_TARGET_PC` for
  platform-specific code. Within Arduino, use `ARDUINO_ARCH_ESP32`, `ARDUINO_ARCH_ESP8266`,
  `STM32` guards as needed.

- **No dynamic allocation** in hot paths — the firmware runs on MCUs with limited RAM.
  Prefer stack allocation and static buffers.

- **Comment style**: Comments explain *why*, not *what*. One-line comments preferred.
  Multi-line `/* */` blocks reserved for license headers only.

### File Structure Pattern

Every module typically has:
```
hasp_foo.h   — public API, struct definitions
hasp_foo.cpp — implementation + module-private helpers
```

Headers use `#ifndef HASP_FOO_H / #define HASP_FOO_H / #endif` guards.
All headers include `hasplib.h` as the first project include.

### JSONL Page Format

Pages are defined in **JSON Lines** format (one JSON object per line):

```jsonl
{"page":1,"id":1,"obj":"btn","x":10,"y":10,"w":100,"h":50,"text":"ON"}
{"page":1,"id":2,"obj":"label","x":10,"y":70,"w":200,"h":30,"text":"Hello"}
```

Object IDs are 1–255 per page. Page 0 is the global/overlay layer.

### MQTT Topic Structure

```
hasp/<nodename>/command/<cmd>        — incoming commands
hasp/<nodename>/command/p<page>b<id> — object attribute commands
hasp/<nodename>/state/<subtopic>     — outgoing state
hasp/<nodename>/state/p<page>b<id>  — object state events
```

Default node name: `plate` (override with `MQTT_NODENAME`).

---

## Driver Architecture

### Display Drivers (`src/drv/tft/`)

All display drivers implement `tft_driver.h`. Select at compile time via build flags.
The abstract interface covers:
- `init()` / `show_stats()`
- `flush()` — called by LVGL flush callback
- Backlight control

### Touch Drivers (`src/drv/touch/`)

All touch drivers implement `touch_driver.h`. Selected via compile-time flags.
`touch_helper.h` provides shared calibration utilities.

---

## Internationalization

14 languages supported as compile-time header files in `src/lang/`:
`en_US`, `de_DE`, `fr_FR`, `es_ES`, `pt_PT`, `pt_BR`, `da_DK`, `sv_SE`,
`nl_NL`, `hu_HU`, `ro_RO`, `ru_RU`, `zh_CN`, `vi_VN`.

Select via `HASP_USE_LANGUAGE` define. Web UI strings live in `data/` JSON files
(one per locale) and are served by the HTTP server at runtime.

---

## Adding a New Board

1. Create `user_setups/<family>/<boardname>.ini` modeled on a similar existing env.
2. Set display/touch driver flags, pin definitions, flash size, partition scheme.
3. Add a JSON board definition in `boards/` if a custom partition scheme is needed.
4. Reference the new env in `user_setups/<family>/_<family>.ini` or include it directly.
5. Add the env to `.github/workflows/build.yaml` matrix for CI coverage.

## Adding a New Attribute

1. Add the string → handler mapping in `src/hasp/hasp_attribute.cpp` using the existing
   dispatch pattern and helper macros from `hasp_attribute_helper.h`.
2. Add the `HASP_ATTR_TYPE_*` enum value in `hasp_attribute.h` if a new type is needed.
3. Implement `attr_out_*()` publishing for the read path.

## Adding a New MQTT Command

1. Add a `haspCommand_t` entry (string + function pointer) to the command table in
   `src/hasp/hasp_dispatch.cpp`.
2. Implement the handler with signature `void my_handler(const char*, const char*, uint8_t)`.
3. Use `dispatch_state_subtopic()` to publish responses.

---

## Testing

Integration tests use **Tavern** (MQTT-based YAML test cases) and **Robot Framework**.

```
test/
├── config_template.yaml     — MQTT broker connection settings
├── connect.robot            — Connection setup
├── hasp-lvgl.robot          — System-level tests
├── keywords.robot           — Shared Robot keywords
├── pubsub.robot             — Pub/sub flow tests
└── test_*.tavern.yaml       — Per-widget/feature MQTT test suites
```

To run tests: configure `test/config_template.yaml` with broker details, then use
`tavern-ci test/test_*.tavern.yaml` or the Robot Framework runner.

There are **no unit tests** for the embedded C++ code — testing is done against a
running device or the desktop build via MQTT.

---

## CI / CD

- **`build.yaml`** — triggers on push to `master` and releases; builds all ESP32 and STM32
  environments in parallel matrix jobs using PlatformIO on `ubuntu-latest`.
- **`build_linux.yaml`** — builds the Linux/desktop target separately.
- **`release.yml`** — packages firmware binaries and creates GitHub releases.
- **Caching**: pip and PlatformIO caches keyed on lockfiles for fast CI.
- Submodules (`freetype`) must be checked out: `git submodule update --init --recursive`.

---

## Dependencies

| Library | Version | Purpose |
|---------|---------|---------|
| LVGL | v7 (HASwitchPlate fork) | Graphics engine |
| ArduinoJson | ^6.21.5 | JSON parsing |
| lv_lib_png/bmp/gif | v7 | Image format support |
| LovyanGFX | ^1.1.12 | Display driver (optional) |
| TFT_eSPI | 2.5.43 | Display driver (optional) |
| GFX Library for Arduino | 1.4.7 | Display driver (optional) |
| Paho MQTT | — | MQTT client (PC target) |
| PubSubClient | — | MQTT client (ESP8266/ESP32) |
| WireGuard-ESP32 | — | Optional VPN support |
| FreeType | — | Optional scalable font support |

---

## Common Pitfalls

- **Do not** include `<Arduino.h>` directly — include `hasplib.h` which handles platform
  abstraction. On PC builds `Arduino.h` is absent.
- **Feature flags default** to sensible values in `hasp_conf.h`. Override only in
  `user_config_override.h`, never by editing `hasp_conf.h` directly.
- **LVGL is v7**, not v8. The LVGL v8 API (`lv_obj_set_style_*` flat style functions) is
  incompatible. Use v7 style API (`lv_obj_set_style_local_*`).
- **Flash size matters**: firmware + LVGL is large. Ensure the partition scheme in the
  board `.ini` allocates sufficient app partition space.
- **`platformio_override.ini` is gitignored** by convention — never commit local build
  selections to the repo.
- The **`lib_deps` comments warning** in `platformio.ini` is real: do not put comments
  after GitHub URLs in lib_deps or PlatformIO will loop fetching them.
