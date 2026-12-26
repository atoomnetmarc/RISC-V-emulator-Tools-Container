![](RISC-V-emulator-Tools-Container-running-invisibly.png)

# riscv-emulator-tools-container

This container image generates and runs the [RISC-V Architectural Certification Tests](https://github.com/riscv/riscv-arch-test) (ACT4) for [the RISC-V emulator](https://github.com/atoomnetmarc/RISC-V-emulator). It contains:

- the ACT4 framework
- the Sail reference simulator (RV32 and RV64)
- the gems of the RISC-V Unified Database (UDB)
- the Python virtual environment
- the xPack `riscv-none-elf-gcc` bare-metal toolchain, also available under the `riscv64-unknown-elf-*` names

The Dockerfile ARGs pin all versions.

The image does not contain the emulator, which is the device under test (DUT). Build the emulator on the host with PlatformIO and mount it at `/emulator`. The script `scripts/act_container.sh` in [RISC-V-emulator-ACT](https://github.com/atoomnetmarc/RISC-V-emulator-ACT) does the mounting. See the README of that repository for daily use.

## Build

```bash
podman build --log-level debug --build-arg UBUNTU_MIRROR=http://nl.archive.ubuntu.com/ubuntu -t riscv-emulator-tools-container . && podman image prune -f
```

[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)
