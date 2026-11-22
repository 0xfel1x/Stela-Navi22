<h1 align="center">
  <img src="assets/stela-icon.png" alt="" width="96"><br>
  Stela for AMD Navi 22
</h1>

This fork adds experimental AMD Navi 22 support to [Stela](https://github.com/tylertms/Stela).
Stela is a UEFI program that translates arm64 code to x86-64 and presents the
PC to macOS as an M2 Mac mini. To try a Radeon RX 6700, RX 6700 XT or RX 6750 XT,
[build the Navi 22 installer](#build) on Linux.

> [!WARNING]
Stela is still in development. It is slow and still may not boot on supported hardware. Fixes are on the way, please submit a GitHub Issue with your boot logs if you encounter an error!

## Translator

An ahead-of-time and just-in-time compiler translates arm64e code to x86-64.
It covers more than 3,000 AArch64 instruction encodings, maps guest registers
to host registers and caches translated code.

## NVIDIA driver

The Metal driver compiles AIR, Metal's shader IR, directly to NIR, Mesa's IR,
and supports the Metal3 and Apple7 GPU families.

## AMD Navi 22

The fork uses Stela's existing AMDGPU kernel driver and Mesa RADV backend for
Metal. At boot, the loader uses the GPU's PCI ID to select the Navy Flounder
firmware. The Radeon RX 6700 XT that prompted this port reports `1002:73df`.

**Tested on the build host.** The loader compiled with Rust 1.99.1. For each
of the nine Navi 22 PCI IDs, it served all twelve firmware requests from the
installer bundle and returned the expected bytes, including both MEC filenames.

**Still to verify.** A complete Navi 22 EFI build, a boot on a physical card,
display output and Metal acceleration.

## Hardware requirements

| Part | Requirement |
|---|---|
| CPU | Intel or AMD x86-64-v2 (Intel Nehalem, AMD Bulldozer or newer). AVX2 and AVX-512 are used when present. |
| Memory | 8 GB or more. |
| Firmware | 64-bit UEFI with Secure Boot off. |
| GPU | NVIDIA GeForce GTX 16 or RTX 20, 30, 40 or 50 series. Experimental AMD Navi 22 support requires the `--radv` build. |
| Disk | NVMe, or SATA in AHCI mode. 60 GB or more for macOS: a GPT partition or a whole disk to erase. |
| USB stick | 8 GB for the Online installer, 32 GB for the Offline installer. |
| Ethernet | Intel I225, I226, I210, I211, I350, 82574L, 82575, 82576, 82579, 82580, I217, I218, I219.<br>Realtek RTL8111, RTL8168, RTL8169, RTL8411, RTL8125, RTL8126, Killer E2600, E3000.<br>Broadcom BCM5720, BCM5761, BCM5762.<br>Aquantia AQC100, AQC107, AQC108, AQC109, AQC111, AQC112, AQC113, AQC114, AQC115C, AQC116C.<br>Qualcomm Atheros AR8131, AR8132, AR8151, AR8152, AR8161, AR8162, AR8171, AR8172, Killer E2200, E2400, E2500.<br>USB: Realtek RTL8152, RTL8153, RTL8156, ASIX AX88179, AX88178A, AX88772, CDC ECM and NCM. |
| Wi-Fi | None currently supported. |
| Bluetooth | None currently supported. |
| Audio | None currently supported. |
| USB | xHCI (USB 3) and EHCI controllers, hubs, USB disks. |
| Input | USB keyboards and mice. PS/2 keyboards, mice and Synaptics or Elantech touchpads. |

## Install

1. For Navi 22, use the `target/release/stela` executable from the [fork build](#build).
   For the standard NVIDIA installer, use the [upstream releases](https://github.com/tylertms/Stela/releases).
2. Run `sudo ./stela` (Linux, macOS) or double-click `stela.exe`
   (Windows).
3. Choose the USB stick and the installer, then confirm. This erases the USB
   stick.
4. Boot the PC from the USB stick.

## Update

For a Navi 22 stick, build the updated fork with `--radv` and use that
executable for the update. Plug the USB stick in and run this from the
directory containing `stela`:

```sh
sudo ./stela update
```

On Windows, open Terminal with Run as administrator and run:

```
.\stela.exe update
```

## Logs

If Stela does not work, plug the USB stick into any computer with `stela` and
save the boot log. Include `log.txt` in your GitHub Issue. Save it before you
start Stela again many times: the log keeps the start of each of the last
eight boots, but only the latest part of a long run.

```sh
sudo ./stela log --output log.txt
```

On Windows, open Terminal with Run as administrator and run:

```
.\stela.exe log --output log.txt
```

## Build

You need [Rust](https://rustup.rs), git, Python 3.10 or newer, and LLVM 21,
22 or 23 with Clang, LLD and libclang. On macOS, Xcode's Apple clang 21 or
newer also works.

For Navi 22, use a Linux build host with glslang, Clang development files,
SPIRV-Tools and the SPIRV-LLVM-Translator matching the installed LLVM.

```sh
git clone https://github.com/0xfel1x/Stela-Navi22.git
cd Stela-Navi22
cargo xtask dist --radv
```

The build produces `target/release/stela` with the AMDGPU/RADV EFI image
embedded and enables the matching firmware bundle in the installer.
The first build fetches and compiles Linux, Mesa and LLVM sources.
For the standard NVIDIA build, run `cargo xtask dist`.

## Legal

Stela contains no Apple software. You are responsible for following Apple's
software license agreement and terms of use.

Stela's code is GPL-2.0-or-later. See [LICENSE](LICENSE) and [NOTICE](NOTICE).

## Community

[Discord Server](https://discord.gg/aSkwrJEMYc)
