# BioSensor

BioSensor is an independently developed Vulkan driver for Qualcomm Adreno GPUs on Android, built on top of upstream Mesa Turnip and extended with additional features, hardware-specific optimizations, and fixes.

It is distributed as an Adrenotools-compatible driver package, making it easy to use with emulators and other Android applications that support loading custom Vulkan drivers.

The latest release is **BioSensor MK-VI**. You can find it on the [Releases](../../releases) page.

## Requirements

Before installing BioSensor, make sure your device meets the following requirements:

- Android 13 or later.
- A Qualcomm Adreno 6xx, 7xx, or 8xx GPU using the stock KGSL kernel driver.
- An application with support for installing and loading Adrenotools-compatible driver packages.

## Installation

Getting started with BioSensor is straightforward:

1. Download the latest `BioSensor-MK-(version).zip` package from the [Releases](../../releases) page.
2. Open your application's driver manager and install the ZIP package directly, without extracting it.
3. Once installed, select **BioSensor MK-(version)** as the active Vulkan driver.

The exact installation steps may vary slightly depending on the application you're using.

## Tested devices

BioSensor has been tested on a range of Qualcomm Adreno platforms, including handheld gaming devices and smartphones.

The following devices have been used for development and validation:

| Device | SoC / GPU |
| --- | --- |
| Retroid Pocket Duo | Adreno 722 |
| Retroid Pocket Nova | Adreno 740 |
| AYN Odin 3 | Adreno 830 |
| AYANEO Pocket EVO | Snapdragon G3x Gen 2 |
| AYANEO Pocket S2 Pro | Snapdragon G3 Gen 3 |

Additional GPU models have also been tested during development. For detailed hardware coverage and individual validation results, see the [release notes](../../releases/latest).

## Driver options

BioSensor includes several configurable options for controlling specific features and debugging behavior.

If your application supports custom environment variables, you can use the following options:

| Variable | Description |
| --- | --- |
| `TU_DEBUG=nomesh` | Disables native mesh shader support on Adreno 8xx. |
| `TU_DESCRIPTOR_HEAP=0` | Disables `VK_EXT_descriptor_heap`. |
| `TU_DRAW_TABLE=0` | Disables the fixed-stride draw table. |
| `TU_DEBUG=computeq` | Enables the experimental LPAC compute queue. |
| `tu_vram_size_mb=<MiB>` | Sets the video memory size reported to applications, up to 7/8 of the system RAM. |
| `tu_expose_shader_float64=true` | Exposes software-emulated fp64 support to applications. This is already enabled by default for DXVK and vkd3d-proton. |

Most of these options are intended for troubleshooting, compatibility testing, or experimenting with individual driver features. Unless you have a specific reason to change them, the bundled defaults are recommended.

## License and credits

BioSensor is distributed in binary form and incorporates Mesa and other third-party components, each remaining subject to their respective licenses.

Third-party license notices are in [NOTICE.txt](NOTICE.txt), and the work from other projects used in each release is credited in [CREDITS.md](CREDITS.md).
