# OpenTrickler v2 — RP2040 + RP2350 Unified Firmware

Firmware for the OpenTrickler Controller supporting both **Raspberry Pi RP2040** (Pico W) and **RP2350** (Pico 2W) from a single codebase.

> Based on the original [CavemansToys/OpenTrickler-v2](https://github.com/CavemansToys/OpenTrickler-v2) project.

---

## Branch Unification (rp2040 + rp2350)

Previously the project maintained two separate branches:

| Branch | Target | Float | Heap | Optimization |
|--------|--------|-------|------|--------------|
| `rp2040` | Pico W (Cortex-M0+) | Software (libm) | 128 KB | `-Os` |
| `rp2350` | Pico 2W (Cortex-M33) | **Hardware FPU** | 256 KB | `-O3` |

These have been merged into a single `rp2350` branch that builds correctly for both chips. The chip is selected at CMake configure time via `-DPICO_BOARD`.

### What changed

#### `CMakeLists.txt`
- Default board changed to `pico_w` (RP2040) — safer default; RP2350 requires explicit `-DPICO_BOARD=pico2_w`
- `TARGET_NAME` is now set **after** `include(pico_sdk_init.cmake)` based on the detected `PICO_PLATFORM`, producing either `OpenTrickler_2.9.0_RP2040.uf2` or `OpenTrickler_2.9.0_RP2350.uf2`
- Release optimization is now platform-aware:
  - RP2040 → `-Os` (saves flash; 264 KB limit matters)
  - RP2350 → `-O3` (leverages hardware FPU and larger flash)
- FreeRTOS port selection already handled both chips; the `else()` fallback now defaults to RP2040
- No changes to calculation code (`charge_mode.cpp`, `ai_tuning.c`, etc.) — the pico-sdk toolchain automatically applies hardware FPU ABI (`-mfpu=fpv5-sp-d16 -mfloat-abi=hard`) for RP2350 and software float for RP2040

#### `src/FreeRTOSConfig.h`
Three values are now conditional on the `PICO_RP2350` macro (defined by pico-sdk):

```c
// Heap — RP2350 has 520 KB RAM, RP2040 has 264 KB RAM
#if defined(PICO_RP2350)
#define configTOTAL_HEAP_SIZE   (256*1024)
#else
#define configTOTAL_HEAP_SIZE   (128*1024)
#endif

// Timer task stack — software float needs more stack on RP2040
#if defined(PICO_RP2350)
#define configTIMER_TASK_STACK_DEPTH   512
#else
#define configTIMER_TASK_STACK_DEPTH   1024
#endif

// FPU context save/restore on task switch
// RP2350 Cortex-M33 has hardware FPU; RP2040 Cortex-M0+ does not
#if defined(PICO_RP2350)
#define configENABLE_FPU   1
#else
#define configENABLE_FPU   0
#endif
```

---

## Building

### Prerequisites
- CMake 3.25+
- ARM GCC toolchain (`arm-none-eabi-gcc`)
- pico-sdk (included as submodule in `library/pico-sdk`)

### RP2040 — Pico W
```bash
mkdir build_rp2040 && cd build_rp2040
cmake -DPICO_BOARD=pico_w -DCMAKE_BUILD_TYPE=Release ..
make -j4
# Output: OpenTrickler_2.9.0_RP2040.uf2
```

### RP2350 — Pico 2W
```bash
mkdir build_rp2350 && cd build_rp2350
cmake -DPICO_BOARD=pico2_w -DCMAKE_BUILD_TYPE=Release ..
make -j4
# Output: OpenTrickler_2.9.0_RP2350.uf2
```

### Display variants (RP2350 only)
```bash
# TFT 3.5" 480x320 color touch display
cmake -DPICO_BOARD=pico2_w -DUSE_TFT35=ON ..

# TFT 4.3" 480x272 color touch display
cmake -DPICO_BOARD=pico2_w -DUSE_TFT43=ON ..

# Default: Mini 12864 monochrome display (both chips)
```

---

## Features

### Scales Supported
- A&D
- GNG *(not working)*
- Creedmoor
- Radwag
- Sartorius
- Steinberg
- US Solid
- JM Science
- Generic

### Charge Mode
- Coarse/Fine trickler control (PID)
- Precharge mode
- Pulse mode (for slow scales)
- Auto-zero on cup return
- Configurable stop thresholds
- Decimal place settings
- Neopixel status colors

### AI Tuning
- Auto PID tuning
- Time targets (coarse/total)
- ML data collection

### Hardware
- Mini 12864 display (both chips)
- TFT 3.5" / 4.3" color touch display (RP2350)
- Rotary encoder
- Neopixel LED
- Servo gate control
- TMC stepper drivers (2130/2209/5160)
- EEPROM profiles

### Connectivity
- WiFi (AP mode + station)
- Web portal (REST API)
- mDNS

### Other
- Cleanup mode (reverse motors)
- Multiple profiles
- CRC data validation
- Error handling system
- Flash storage
- Display mirroring

---

## Hardware

### Pinout (Pico W / Pico 2W — identical GPIO layout)

| Function | Pin |
|----------|-----|
| Scale UART (TX/RX) | GPIO 0 / 1 |
| Coarse motor STEP/DIR/EN | GPIO 3 / 2 / 6 |
| Fine motor STEP/DIR/EN | GPIO 8 / 7 / 9 |
| Motor UART (TX/RX) | GPIO 4 / 5 |
| EEPROM I2C (SDA/SCL) | GPIO 10 / 11 |
| Neopixel | GPIO 13 |
| Encoder | GPIO 14 / 15 / 22 |
| Display SPI | GPIO 16–21 |
| Servo 0 / 1 | GPIO 26 / 27 |
