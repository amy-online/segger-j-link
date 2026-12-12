<h1 align="center">Segger J Link - Hardware Debug Probe and Flash Tool on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-166534?style=flat&labelColor=161b22" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0969da?style=flat&logo=windows&logoColor=white&labelColor=161b22" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat&labelColor=161b22" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-0969da?style=flat&labelColor=161b22" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-44cc11?style=flat&labelColor=161b22" alt="Release v1.0"></p>

<p align="center"><i>Segger J Link - debug probe, JTAG SWD flashing, ARM firmware debug, Windows driver</i></p>

<p align="center"><img src="./assets/cover.png" alt="Segger J Link on Windows, reference page banner" width="100%"></p>

<h2 align="center">Install Guide for Windows 10/11</h2>

<p align="center">
  <a href="https://amy-online.github.io/segger-j-link/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Segger J Link

Segger J Link is a USB debug probe from SEGGER Microcontroller for ARM-based microcontrollers. It connects over JTAG or SWD to flash firmware and step through code on the target, driven from Windows by the J-Link Software and Documentation Pack.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Dual-core 1.6 GHz | Quad-core 2.5 GHz or faster |
| RAM | 4 GB | 8 GB |
| USB | USB 2.0 port | USB 3.0 port, direct not through a hub |
| Storage | 500 MB free for the software pack | 1 GB free, plus room for firmware images |
| Target interface | One JTAG or SWD header on the board | SWD header plus optional VCP UART pins |

## Recipes

### Recipe 1: Flash a firmware image to the target

Program a built `.hex` or `.bin` file into the microcontroller without opening a debugger session.

1. Connect the J-Link probe to the board's SWD header and to a USB port, then open J-Flash.
2. Create a new project and pick the exact target device from the device list.
3. Open `File > Open data file` and select the `.hex` or `.bin` you want to program.
4. Press `F5` (Production Programming) and let the erase, program, and verify phases finish.

**Gotcha:** A raw `.bin` needs an explicit start address set in the project, otherwise it flashes at address 0 and the target will not boot.

### Recipe 2: Step through code in a debug session

Load symbols and control execution line by line on the target.

1. In your IDE (Keil, IAR, or Eclipse), select J-Link as the debug adapter and start the debug session.
2. Set a breakpoint on `main` and hit `F5` to run until it is hit.
3. Use `F10` to step over and `F11` to step into functions, watching the register and variable panes.
4. Inspect memory with `View > Memory` and type the address or symbol name you need.

**Gotcha:** An unreachable loop or a fault handler that resets the core can make it look like the debugger froze; check that the breakpoint vector table address matches your linked image.

### Recipe 3: Recover a bricked target with a connect-under-reset

Attach to a board that locks up before the debug port initializes.

1. Open J-Link Commander and type `connect`.
2. Enter the device name, then choose S (SWD) as the interface.
3. When asked, hold the board's reset button and answer Y for connect under reset.
4. Once connected, press `f` to run the firmware, then erase and reflash a known-good image.

**Gotcha:** Firmware that disables the debug port in its early clock setup will keep refusing connections until you hold reset through the entire connection handshake.
​
### Recipe 4: Capture trace data with J-Trace

Record instruction execution to diagnose timing and crash issues.

1. Confirm the board exposes a trace pin header wired to the J-Trace probe, not just SWD.
2. Open J-Link Trace Viewer and select the trace clock and pin configuration for your MCU.
3. Start a capture, then reproduce the fault or timing path you want to inspect.
4. Stop the capture and review the instruction timeline and coverage windows.

**Gotcha:** Trace buffer depth is set at capture start; too shallow a buffer truncates the window before your fault happens and gives no warning.

### Recipe 5: Script repeatable batch flashing

Run the same image onto a run of boards without clicking through the GUI.

1. Copy `JLink.exe` and the project's `JLinkScript` or J-Flash project file next to your firmware image.
2. Write a command file with `device`, `si SWD`, `speed`, `connect`, `erase`, `loadfile`, `verify`, and `exit`.
3. Call it from a batch file: `JLink.exe -CommanderScript flash.jlink`.
4. Check the process exit code before moving the board to the next station.

**Gotcha:** `loadfile` returns success even if the target was not connected unless you add `verify`, so the exit code alone is not proof the flash worked.

### Recipe 6: Update the J-Link firmware and driver

Keep the probe and the Windows driver in step with the software pack.

1. Open J-Link Configurator and confirm the probe serial number is detected.
2. Choose `Update firmware` and let the probe reboot into the new version.
3. Reinstall the J-Link Software and Documentation Pack if Windows shows a driver mismatch.
4. Reconnect and confirm the firmware version reported in J-Link Commander matches the pack.

**Gotcha:** A firmware update twice needs a power cycle of the probe; if Configurator reports "not connected" right after updating, unplug and replug before troubleshooting drivers.

## FAQ

### Which target interfaces does J-Link support?

JTAG, SWD, and cJTAG are supported on ARM cores, with additional vendor-specific interfaces on some devices. The connection method is selected per project in the IDE or in J-Link Commander.
​
### Why does J-Link Commander fail to find the target device?

Usually the device name does not match the MCU part, or the interface speed is too high for the board wiring. Lower the speed first, then verify the SWDIO and SWCLK pins are not swapped.

### Can I run more than one J-Link probe on the same PC?

Yes, as long as each probe has a unique serial number and your tools address it by serial or by USB port. J-Link Configurator lists the connected probes and lets you set an alias.

### What does the reset pin on the J-Link connector actually do?

It drives the target's nRESET line for connect-under-reset and for controlled resets during a debug session. Leaving it unconnected still works for many boards but removes recovery options on stubborn targets.

## Notes

J-Link is a product of SEGGER Microcontroller GmbH. J-Link, J-Trace, and J-Flash are trademarks of SEGGER. Target device support changes with each software pack release, so confirm your MCU against the current supported devices list.

<!-- m:b563de69af -->
