# Orange Pi 4 Pro (Allwinner A733) on Armbian

The goal is complete support for the Orange Pi 4 Pro in Armbian: every component of the board working in an Armbian
image, delivered as small pull requests to `armbian/build`. This is the documentation of the changes in this branch
and of how they were verified: boot from NVMe, HDMI, game controllers. The open GPU driver, hardware video decoding and
the SC Controller packages are developed in the project repository, which has their patches, build scripts and the full
project: https://github.com/djairjr/Armbian_OrangePi4Pro_Full_Setup.

## What works

| Area | State |
|---|---|
| Boot from NVMe (M.2) | Works on the running board: six warm reboots found the SSD; cold starts were not counted. Needs the PCIe reset patch ([details](boot-and-storage.md)). |
| HDMI picture from power-on | Works on the maintainer's 2017 Samsung TV, whose EDID prefers 1366x768: logo, console and desktop login show a picture, because U-Boot calculates the HDMI PHY PLL. Other TVs are untested ([details](hdmi-and-cec.md)). |
| HDMI CEC | Works (`/dev/cec0`). |
| Wi-Fi and Bluetooth (AIC8800), Ethernet | Work. |
| Game controllers | Work ([details](game-controllers.md)). |
| Open GPU driver | Outside this branch ([details](gpu-open-driver.md)). |
| Hardware video decoding | Outside this branch ([details](video-decoding.md)). |
| eMMC, MIPI camera and display, NPU, audio jacks | Not tested by this project (the NPU module loads; the board has no eMMC fitted). |

## Read in this order

1. [Building the image](building-the-image.md)
2. [Boot chain and storage](boot-and-storage.md)
3. [HDMI and CEC](hdmi-and-cec.md)
4. [Game controllers](game-controllers.md)
5. [Video decoding](video-decoding.md)
6. [Open GPU driver](gpu-open-driver.md)
7. [Tests and results](testing.md)
8. [Status of the Armbian pull requests](armbian-upstream.md)
9. [Recovery](recovery.md)

## What this branch changes

The series on top of `armbian/build` (base commit `31f19c4d`), plus the commit that adds this documentation. The same
patches are in the project repository under `armbian/series/`; the state of each pull request is in
[armbian-upstream.md](armbian-upstream.md).

| Series | Change |
|---|---|
| 0001 | PCIe: reset the NVMe endpoint on every boot (kernel) |
| 0004 | Kernel config: game controller drivers |
| 0005 | Kernel config of the working board |
| 0006 | Board defaults: boot environment, initramfs and console files |
| 0007 | Kernel config: wired Xbox pads, and the logo argument in the boot script |
| 0012 | U-Boot: calculate the HDMI top PHY PLL for clocks that are not in the table |

The forced HDMI timing patch and the 1080p preference are no longer part of the series: the cause was the U-Boot PLL
(0012).
