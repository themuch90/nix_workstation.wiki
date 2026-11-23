# Drivers and firmware

[Italiano](Driver-e-firmware)

The `my.hardware.drivers` module always enables the full firmware (Wi-Fi, GPU,
Bluetooth), CPU microcode, graphics acceleration, Bluetooth, the most common
printer drivers (HP, Epson/Canon via [Gutenprint](https://gimp-print.sourceforge.io), Brother laser) and driverless
network/USB scanners.

## `driver-check`

The **graphics driver** depends on the PC:

```bash
sudo driver-check                 # full analysis
sudo driver-check --no-firmware   # without the BIOS/firmware update check
```

It shows:

- CPU, microcode and kernel;
- graphics cards with the driver in use and the recommended one (Intel, AMD,
  NVIDIA, also hybrid laptops with PRIME offload);
- PCI devices without a driver and firmware errors in the log;
- BIOS/SSD/dock updates via [fwupd/LVFS](https://fwupd.org) (`sudo fwupdmgr update`);
- the differences from the current configuration and **the
  `my.hardware.drivers` block to paste** into `hosts/<pc>/default.nix`.

Then `sudo config-update` applies and pushes the change.

## NVIDIA

| GPU | `nvidia.driver` | `nvidia.open` |
|---|---|---|
| GTX 16xx, RTX 20xx and newer | `stable` | `true` |
| Maxwell / Pascal / Volta (GTX 7xx–10xx, Quadro M/P) | `legacy_580` | `false` |
| Kepler (GTX 6xx–7xx) | `legacy_470` | `false` |
| Fermi (GTX 4xx–5xx) | `legacy_390` | `false` |

On hybrid laptops applications use the integrated graphics; to start one on
the NVIDIA GPU: `nvidia-offload <program>`.
