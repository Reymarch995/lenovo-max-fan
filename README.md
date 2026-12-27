# lenovo-max-fan

A small Linux userspace controller that keeps Lenovo's VPC FAST/cleaning fan
mode active by safely retriggering it through the kernel's `fan_mode` sysfs
interface.

> [!CAUTION]
> **This software has been tested on exactly one machine: DMI model `LENOVO
> 83D5`.** It is experimental on every other model. Lenovo firmware interfaces
> are undocumented and model-specific; sysfs paths, write values, readback
> states, timings, and physical behavior may differ. Do not assume that another
> Lenovo laptop is compatible merely because it exposes a file named
> `fan_mode`. Review the code and technical notes before running it.

This is not a generic fan-curve or RPM controller. On the tested machine,
`fan_mode=1` starts the firmware's built-in FAST/cleaning cycle. The controller
briefly returns to NORMAL and re-enters FAST every 8.5 seconds so the firmware
does not reach the low-speed part of that cycle.

## Tested hardware

The tested configuration was:

- Lenovo IdeaPad Pro 5 16AHP9
- DMI model `LENOVO 83D5`
- AMD Ryzen 7 8845HS
- NVIDIA GeForce RTX 4050 Laptop GPU, 6 GB
- Dual-fan cooling system
- CachyOS Linux
- Linux 7.2.x
- Lenovo `VPC2004` interface exposed by the Linux `ideapad_laptop` driver

## Observed behavior on `LENOVO 83D5`

- NORMAL is requested by writing `0`; the firmware reads back `133`.
- FAST is requested by writing `1`; the firmware reads back `3`.
- FAST produced approximately 6,800–7,100 RPM across the two fans.
- A NORMAL → FAST retrigger every 8.5 seconds kept the fans near that range,
  with brief dips during transitions.
- Rewriting FAST alone did not restart the firmware cycle.

These numbers are observations, not a specification. See
[the technical notes](docs/technical-notes.md) for the evidence and limitations.

## Safety design

The controller:

- starts only while external AC power is present and keeps checking for it;
- confirms firmware readback after NORMAL and FAST requests;
- writes `fan_mode=0` on normal exit, handled signals, and controller errors;
- has an independent systemd `ExecStopPost` reset, including when the main
  process is killed;
- uses the kernel-exposed VPC sysfs interface for NORMAL and FAST, opens EC
  telemetry read-only for RPM-based features, and uses `acpi_call` for the
  optional Lenovo firmware preset; and
- is installed but neither enabled nor started automatically.

The cleanup cannot run after power loss, a kernel crash, or failure of the
firmware/sysfs interface. The laptop's own thermal protections remain essential.
Maximum fan operation is loud and may increase fan wear.

## Requirements

- Linux with Lenovo VPC fan mode exposed at the exact path used in
  [`lenovo-max-fan`](lenovo-max-fan)
- Python 3
- systemd
- root privileges to write the sysfs fan interface
- external AC power

## Install

First inspect `lenovo-max-fan`, `lenovo-max-fan.service`, and `install.sh`.
Then run:

```sh
sudo ./install.sh
```

The installer copies the controller to `/usr/local/sbin/lenovo-max-fan`, copies
the unit to `/etc/systemd/system/lenovo-max-fan.service`, and reloads systemd.
It deliberately does not enable or start the service.

## Use

Start sustained FAST mode manually:

```sh
sudo systemctl start lenovo-max-fan.service
```

Check status and recent messages:

```sh
systemctl status lenovo-max-fan.service
journalctl -u lenovo-max-fan.service -n 30 --no-pager
```

Stop and restore normal firmware control:

```sh
sudo systemctl stop lenovo-max-fan.service
```

### Experimental startup ramp

With the installed fan controllers stopped and AC connected, run this from
the checkout on the Lenovo `83D5`:

```sh
sudo ./lenovo-max-fan --firmware-ramp
```

This option requires BIOS `NQCN33WW`, EC firmware `1.27`, the Performance
profile, `acpi_call`, and read-only `ec_sys` telemetry. It selects Lenovo's
gradual cooling preset until the fans approach 5,500/5,400 RPM, then engages
FAST and restores Performance. If the preset does not reach its target
within 65 seconds, the controller proceeds to FAST. The preset can temporarily
change CPU or GPU thermal limits. Stopping with Ctrl+C restores firmware fan
control and also restores the Performance profile if the ramp is still active.

The shorter pulse-based ramp is also available:

```sh
sudo ./lenovo-max-fan --ramp
```

Startup requests FAST for 0.50 seconds followed by 0.60 seconds in NORMAL,
then FAST for 0.85 seconds followed by 0.55 seconds in NORMAL. Each hold
starts once the firmware confirms the mode. The controller then enters its
usual sustained FAST mode. The firmware determines the RPM response, and
the fans can slow briefly between pulses. Press Ctrl+C to restore firmware
control.

In two AC-powered starts on BIOS `NQCN33WW`, both fans reached 6,400 RPM
about six seconds after launch, compared with about 2.5 seconds for immediate
FAST. RPM dipped between pulses in both runs. Sustained mode reached about
7,100–7,300 RPM, and stopping restored firmware mode `133`.

### Experimental RPM ceiling

With the installed fan controllers stopped, AC connected, and `ec_sys`
available in read-only mode, run this from the checkout on the Lenovo `83D5`:

```sh
sudo ./lenovo-max-fan --rpm-ceiling 5500
```

Choose 3,500 through 7,000 RPM in 500 RPM steps, or 7,200 RPM. At a ceiling
of 5,500 RPM, the controller stays in FAST until either fan reads at least
5,500 RPM. It switches to NORMAL and requests FAST again once both fans
read at most 5,000 RPM. The fan speeds can overshoot or undershoot during
mode changes. In NORMAL the firmware can also choose a speed above the ceiling.
Press Ctrl+C to restore firmware control.

In a ten-second AC-powered test on BIOS `NQCN33WW`, the 5,000 RPM setting
switched to NORMAL at measured readings of 5,100–5,200 RPM and requested
FAST again at 4,400–4,500 RPM after the first boost. The faster fan ranged
from 3,100 to 5,400 RPM after startup while the firmware responded to those
requests. Stopping restored firmware mode `133`.

Do not enable the service at boot until you have independently established
that your exact hardware and firmware behave safely.

## AI assistance and human verification

AI assistance was used substantially during reverse engineering, hypothesis
generation, debugging, implementation, safety review, and documentation. The
result should not be treated as authoritative vendor documentation.

The reported behavior and safety paths were experimentally verified by the user
on real `LENOVO 83D5` hardware, including readback states, fan-speed behavior,
the 8.5-second retrigger, normal shutdown cleanup, and systemd cleanup after the
main process was forcibly killed. No claim is made for other machines.

## Contributing

Reports from other systems are welcome, but please remove serial numbers,
usernames, home-directory paths, and other personal identifiers. Include the
exact DMI model, laptop marketing name, kernel version, VPC interface path,
observed request/readback states, timing, AC-power behavior, and how normal fan
control was restored. Never upload proprietary Lenovo binaries or decompiled
vendor code.

## License

Copyright (C) 2026 lenovo-max-fan contributors.

This project is licensed under the GNU General Public License v3.0 only
(`GPL-3.0-only`). See [LICENSE](LICENSE).
