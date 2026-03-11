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

The goal was to have a single branch that builds correctly for both chips, selected at CMake configure time via `-DPICO_BOARD`.

### Important: this is NOT a `git merge`

The two branches had **no common ancestor** — `rp2350` was created as a fresh start with a completely separate commit history. A standard `git merge` was therefore not possible:

```
fatal: rp2040...rp2350: no merge base
```

However, both branches were already **in sync at the application code level** — they shared the same recent commits (same features, same bug fixes, just different hashes due to the separate histories):

```
Show profile name instead of index in AI tuning drop history table
Fix G&G JJB scale: reset buffer index at start of each poll cycle
Fix scale driver persistence and add Scale Zero/Tare button to web UI
```

The `rp2350` branch already contained all fixes from `rp2040`, plus RP2350-specific additions (non-blocking `motor_init_task`, multi-display support, larger heap). There was no missing application logic to carry over.

What was done instead: the **build system was modified** on the `rp2350` branch to conditionally compile the correct configuration for each chip. No application source files were changed. The result is one source tree that produces the correct firmware for whichever chip is specified at build time.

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
