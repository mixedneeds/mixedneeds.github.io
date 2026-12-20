# mixedneeds.github.io

Public control pages for Mixed Needs devices, served at https://mixedneeds.github.io/.
Everything here is public: no secrets, addresses, names of people or recordings.

- `index.html` → `devices/index.html` → one folder per device.
- `devices/player/`: Web Bluetooth control page for the Thing Plus RP2350 Bluetooth player.
  Source of truth: `tools/dashboard/index.html` in mixedneeds/usbpods-player.

To add a device: make `devices/<name>/index.html` and add a card for it in `devices/index.html`.
