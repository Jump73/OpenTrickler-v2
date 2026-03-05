# OpenTrickler RP2350 Controller
This repo is for the firmware that utilises the Raspberry Pi RP2350 micro controller OpenTrickler RP2350 Controller.

**Looking for Pico W (RP2040)?** Switch to the [rp2040 branch](https://github.com/CavemansToys/OpenTrickler-v2/tree/rp2040).

Join our [discord server](https://discord.gg/ZhdThA2vrW) for help and development information.

## Features

### Scales Supported (PLEASE TEST AND LET ME KNOW)
- A&D
- GNG - not working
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
- ML data collection option

### Hardware
- Mini 12864 display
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
- Cleanup mode (reverse motors ✓)
- Multiple profiles
- CRC data validation
- Error handling system
- Flash storage
- Display mirroring
