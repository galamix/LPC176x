# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A [grblHAL](https://github.com/grblHAL) driver: the hardware abstraction layer implementation that
lets grblHAL (a CNC motion controller firmware, derived from grbl) run on NXP LPC1768/LPC1769
ARM Cortex-M3 processors. This is embedded C firmware, not an application — there is no runtime
package manager, no test suite, and no CI build in this repo. Code here implements the `driver.h`
contract that the grblHAL core expects; the actual G-code interpreter/motion planner lives in the
`src/grbl` submodule, not in this repo.

## Repository layout

- `src/driver.c` / `src/driver.h` — the HAL implementation: `driver_init()`, `driver_setup()`,
  `settings_changed()`, stepper/limit/probe/spindle/coolant callbacks, IRQ handlers
  (`STEPPER_IRQHandler`, `STEPPULSE_IRQHandler`, pin debounce handlers). This is the file most
  driver-level changes touch.
- `src/main.c` — trivial entry point; just calls `grbl_enter()` from the core.
- `src/my_machine.h` — **the single place end users configure a build**: which board map to use
  and which optional features/plugins to compile in (see "Configuration" below). `driver.h`
  explicitly says not to change its own config values — edit `my_machine.h` instead.
- `src/boards/` — per-board pin maps (`*_map.h`) and any board-specific init code (`*.c`), one
  per supported controller board (BTT SKR 1.3/1.4 Turbo/E3 Turbo, MKS SBASE, RAMPS 1.6 on
  Re-ARM, Smoothieboard, plus `generic_map.h` as the fallback/default).
- `src/portmacros.h` — LPC176x GPIO port/pin macro helpers used throughout the pin maps.
- `src/lpc17xx/`, `src/lpc_chip_175x_6x/` — NXP's LPCOpen chip support library (CMSIS + peripheral
  drivers) and the startup/reset code (`cr_startup_lpc175x_6x.c`). Treat as vendored/third-party.
- `src/FatFs/` — vendored FatFs library used for SD card file access.
- USB/serial: `usb_serial.c`, `cdc_vcom.c`, `cdc_uart.h`, `cdc_desc.c`, `app_usbd_cfg.h` — USB CDC
  virtual COM port implementation (used when `USB_SERIAL_CDC` is enabled instead of plain UART).
- `src/i2c.c`, `src/flash.c`, `src/crp.c` — I2C (for EEPROM/keypad), on-chip flash (settings
  storage when no external EEPROM is used), and code-read-protection config.
- `src/grbl-lpc/pwm_driver.c` — spindle PWM driver specific to this chip's timers.
- `linkscripts/` — GNU ARM linker scripts (`memory.ldt`, `user.ldt`, `crp.ldt`) defining flash/RAM
  layout for the LPC1768/1769.
- `Re-ARM Shield pin mappings/` — reference docs for the RAMPS 1.6 pin mapping.

### Submodule dependencies (not vendored — must be fetched)

`src/grbl`, `src/eeprom`, `src/sdcard`, `src/motors`, `src/trinamic`, `src/bluetooth`,
`src/spindle`, `src/laser`, and `src/keypad` are all **git submodules** pointing at other
`grblHAL` org repos (core, and the shared cross-platform plugins). They are checked out empty in
a fresh clone. Before any code that references `grbl/*.h`, plugin headers, or motor/spindle/laser
plugin code will resolve, run:

```sh
git submodule update --init --recursive
```

If a submodule appears empty while investigating a symbol you can't find in this repo, look in
the corresponding upstream repo (e.g. an undefined symbol from `grbl/hal.h` lives in
`grblHAL/core`, not here) rather than assuming it's missing/broken.

## Build / flash / debug

There is no command-line build (no Makefile/CMake at the repo root) — this project is built via
**NXP MCUXpresso IDE** (Eclipse CDT-based), using the `.project`/`.cproject` files at the repo
root. To build:

1. Import the project into MCUXpresso IDE (File → Import → existing project).
2. `git submodule update --init --recursive` first if not already done (see above).
3. Select a build configuration from the IDE dropdown, then Build:
   - **Debug** / **Release** — standard builds, produce `Firmware.axf`.
   - **BL_0x4000** — builds `Firmware.bin` for flashing via the Smoothieboard DFU bootloader
     (SD-card transfer), offset at 0x4000. Use this configuration specifically for boards using
     the Smoothieboard bootloader flashing method.
4. Flashing/debugging configs are provided as Eclipse `.launch` files at the repo root:
   `GRBL Driver LPC176x JLink Debug.launch` (Segger J-Link) and
   `GRBL Driver LPC176x LinkServer Debug.launch` (NXP LinkServer/CMSIS-DAP probes).

There are no unit tests in this repo — correctness is validated by flashing to real hardware and
exercising it with a G-code sender / grblHAL's `$` system commands. When changing driver code,
reason about it against the `hal.h` contract in the `grbl` submodule and existing board
implementations, since there's no automated way to verify behavior here.

## Configuration model

Compile-time feature selection, not runtime config:

- **Board selection**: exactly one `#define BOARD_...` (or `SMOOTHIEBOARD`) may be uncommented at
  the top of `src/my_machine.h`. None enabled → falls back to `boards/generic_map.h`. Adding a new
  board means adding a `boards/<name>_map.h` pin map (and optional `boards/<name>.c` for
  board-specific init) and wiring the `#elif defined(BOARD_...)` chain in both `my_machine.h`
  (comment list) and `driver.h` (include chain).
- **Feature/plugin enable**: also in `my_machine.h` — e.g. `EEPROM_ENABLE`, `SDCARD_ENABLE`,
  `TRINAMIC_ENABLE`, `MPG_ENABLE`, `KEYPAD_ENABLE`, `SPINDLE*_ENABLE`, `MODBUS_ENABLE`,
  `BLUETOOTH_ENABLE`. Many take a numeric value (not just 0/1) selecting a sub-mode — read the
  inline comment above each `#define` before changing it, the meaning varies per option.
  `driver.h` supplies fallback defaults (`#ifndef X #define X 0 #endif`) for anything left
  unconfigured, so new options generally need a default added there too.
- Pin/port assignment macros (`*_PN`, `*_PORT`, `*_PIN`, `*_OUTMODE`/`*_INMODE`) follow a
  consistent naming convention across all `boards/*_map.h` files — `GPIO_SHIFT0..5`, `GPIO_MAP`,
  and `GPIO_BITBAND` (defined in `driver.h`) select how a signal group is written to hardware.
  All step pins (and separately, all direction pins, all limit pins) for a build must share one
  GPIO port — this is a hard constraint enforced by the driver's bit-banding approach, not just
  convention.

## Conventions

- License headers (GPLv3, "Part of grblHAL") are present at the top of every source file —
  preserve them and update the copyright year range when substantially modifying a file.
- Naming follows the upstream grblHAL core convention: HAL callback functions are camelCase
  (`stepperEnable`, `spindleSetState`, `limitsGetState`, `probeGetState`) since they're assigned
  into function-pointer structs (`hal.stepper.*`, `hal.spindle.*`, etc.) defined in the `grbl`
  submodule — match this style for any new HAL callback rather than the snake_case used
  elsewhere in this file.
- `driver.c` guards optional-feature code with the same `#if FEATURE_ENABLE` macros defined via
  `my_machine.h`/`driver.h`, so most of the file compiles conditionally per build configuration —
  when adding driver code for a new feature, follow this pattern rather than introducing runtime
  checks.
