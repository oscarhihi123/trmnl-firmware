# eDisplay firmware for the Seeed reTerminal E1001

This branch is the source of the firmware that eDisplay ships on its displays. It is the
[TRMNL firmware](https://github.com/usetrmnl/trmnl-firmware) (© TRMNL and contributors) at commit
`e93b74ed7206a170df6717320e60cf34f1320c14` (version 1.8.22) with the changes below. Like the original, it is
licensed under the GNU General Public License v3.0; see [LICENSE](LICENSE).

Firmware builds are tagged `1.8.22-ed2`.

## Changes (December 2026)

- **Temperature and humidity sensor.** Turns on the E1001's built-in SHT4x sensor (I2C on GPIO19 and GPIO20), so
  the display reports indoor readings to its server. Files: `include/config.h`, `src/board_config.cpp`.
- **Arrow buttons wake the display.** The two white arrow buttons (GPIO4 and GPIO5) wake the display like the green
  button. The display refreshes at once and sends `Update-Source: button_gpio4` or `button_gpio5`, so the server can
  tell which arrow was pressed. The green button keeps its own wake, set-up portal and double-click behaviour.
  Files: `include/globals.h`, `src/globals.cpp`, `src/sleep_session.cpp`, `src/wake_init.cpp`,
  `src/api-client/header.cpp`.
- **Default server set at build time.** `API_BASE_URL` can be given as a build flag, so displays connect to a
  chosen server without anyone opening Advanced Settings. Without the flag the default stays `https://trmnl.app`.
  File: `include/config.h`.

## Building

With [PlatformIO](https://platformio.org):

```bash
pio run -e seeed_reTerminal_E1001
```

To build in a default server:

```bash
PLATFORMIO_BUILD_FLAGS="'-D API_BASE_URL=\"https://example.com\"'" pio run -e seeed_reTerminal_E1001
```

The firmware is at `.pio/build/seeed_reTerminal_E1001/firmware.bin`. You are free to build your own and install it
on your display.
