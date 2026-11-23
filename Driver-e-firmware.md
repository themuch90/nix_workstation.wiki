# Driver e firmware

[English](en-Drivers-and-firmware)

Il modulo `my.hardware.drivers` attiva sempre il firmware completo (Wi-Fi,
GPU, Bluetooth), il microcodice della CPU, l'accelerazione grafica, il
Bluetooth, i driver delle stampanti più comuni (HP, Epson/Canon via
[Gutenprint](https://gimp-print.sourceforge.io), Brother laser) e gli scanner di rete/USB senza driver.

## `driver-check`

Il **driver video** dipende dal PC:

```bash
sudo driver-check                 # analisi completa
sudo driver-check --no-firmware   # senza controllo aggiornamenti BIOS/firmware
```

Mostra:

- processore, microcodice e kernel;
- schede video con il driver in uso e quello consigliato (Intel, AMD, NVIDIA,
  anche portatili ibridi con PRIME offload);
- dispositivi PCI senza driver ed errori di firmware nel log;
- aggiornamenti di BIOS/SSD/dock via [fwupd/LVFS](https://fwupd.org) (`sudo fwupdmgr update`);
- le differenze con la configurazione attuale e **il blocco
  `my.hardware.drivers` da incollare** in `hosts/<pc>/default.nix`.

Poi `sudo config-update` applica e invia la modifica.

## NVIDIA

| GPU | `nvidia.driver` | `nvidia.open` |
|---|---|---|
| GTX 16xx, RTX 20xx e successive | `stable` | `true` |
| Maxwell / Pascal / Volta (GTX 7xx–10xx, Quadro M/P) | `legacy_580` | `false` |
| Kepler (GTX 6xx–7xx) | `legacy_470` | `false` |
| Fermi (GTX 4xx–5xx) | `legacy_390` | `false` |

Sui portatili ibridi le applicazioni usano la grafica integrata; per avviarne
una sulla NVIDIA: `nvidia-offload <programma>`.
