<div align="center">

# Virtual Device Simulator for Embedded (VDS4E)

**Zero-SDK virtual device simulation for embedded Linux.**

Develop and test embedded Linux applications on standard x86_64 Linux workstations and CI against real `/dev/*` userspace ABIs without waiting for target hardware.

[![License](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](https://github.com/vds4e/vds4e/blob/main/LICENSE)
[![Website](https://img.shields.io/badge/web-vds4e.dev-green.svg)](https://vds4e.dev)
[![Documentation](https://img.shields.io/badge/docs-docs.vds4e.dev-teal.svg)](https://docs.vds4e.dev)

</div>

---

## What is VDS4E?

VDS4E lets embedded Linux teams compile their production application for x86_64 Linux (native toolchain or an x86_64 Yocto sysroot) and run it **unmodified** against standard Linux kernel userspace interfaces:

- **SPI:** `/dev/spidevX.Y` via CUSE (`spi-cuse`)
- **I2C:** `/dev/i2c-X` via CUSE (`i2c-cuse`; `i2cdetect`, `i2cget`, `i2cset`, `i2ctransfer` work unmodified)
- **GPIO:** `/dev/gpiochipX` via Linux `gpio-sim` configfs (`libgpiod` tools work natively)
- **UART:** Kernel-assigned PTY `/dev/pts/N` (`termios`, `stty`)
- **Ethernet:** TAP interface `vdsN` (`ip`, `ping`, `tcpdump`)

No proprietary SDK, no simulator headers, and no mock drivers are required in application code. Deterministic virtual time, declarative register/state models, fault injection, and JUnit/JSON scenario export run locally and in headless CI.

---

## Ecosystem Repositories

| Repository | Purpose |
| :--- | :--- |
| **[vds4e/vds4e](https://github.com/vds4e/vds4e)** | Core Rust simulation runtime, deterministic virtual clock, host ABI adapters, Web UI, CLI, and 11 bundled device packages |
| **[vds4e/devices](https://github.com/vds4e/devices)** | Community device model specifications (EEPROMs, NOR flash, sensors, GPIO/UART/Ethernet peripherals) |
| **[vds4e/adapters](https://github.com/vds4e/adapters)** | Host Linux ABI adapter documentation and specifications (CUSE, `gpio-sim`, PTY, TAP) |
| **[vds4e/registry](https://github.com/vds4e/registry)** | Device package catalog metadata (`catalog.json`) and future OCI distribution index |

---

## Getting Started & Bundled Device Models

Eleven ready-to-run device packages ship directly inside [`vds4e/vds4e`](https://github.com/vds4e/vds4e/tree/main/device-models/examples), including Micron MT25QL256ABA SPI NOR flash, Atmel AT24C128/AT24C256 I2C EEPROMs, Bosch BME280 sensor, and generic SPI, I2C, GPIO, UART, and Ethernet models.

Install the latest Debian package on Ubuntu 22.04/24.04 or Debian 12 (`amd64`):

```bash
curl -fsSL https://raw.githubusercontent.com/vds4e/vds4e/main/scripts/install.sh | bash
```

Or run a headless deterministic scenario from a source checkout:

```bash
vds-cli scenario run \
  device-models/examples/micron-mt25ql256aba8esf-0sit/scenarios/01-read-jedec-id.yaml \
  --json-output result.json
```

Public OCI registry distribution (GHCR) is planned; current workflows use local and bundled device packages.

---

<div align="center">
  <sub>Licensed under Apache-2.0 • <a href="https://vds4e.dev">vds4e.dev</a> • <a href="https://docs.vds4e.dev">docs.vds4e.dev</a></sub>
</div>
