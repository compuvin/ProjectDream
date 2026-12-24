# ProjectDream

ProjectDream is an unofficial Debian 13 port for the Outernet/Othernet Dreamcatcher, based on the Armbian community image for the Olimex A13-SOM. ProjectDream is independently maintained. Armbian does not endorse or support this release. Please report Dreamcatcher-specific issues in this repository.

## Hardware support

The ProjectDream Debian 13 port has booted to a USB serial shell on both the **Dreamcatcher 2.03** and **Dreamcatcher 3.05**.

| Board | Verified support |
| --- | --- |
| **Dreamcatcher 2.03** | The current image has been tested with USB serial login, USB Wi-Fi, activity LEDs, RTL-SDR sample capture, RF input selection, and FM playback through the headphone jack. A normal APT upgrade from Linux 6.18.64 to 6.18.68 was tested on hardware. |
| **Dreamcatcher 3.05 (v3)** | An earlier ProjectDream image reached a Debian 13 USB serial shell. The current release image has not yet been retested on this board. Work is underway to add the 3.05-specific radio drivers and board configuration. |

## Getting started

1. Download `Dreamcatcher-2.03-Debian13-APT-kernel-upgrade.img` from the release and write it to a microSD card with a disk-imaging tool. Writing the image erases the selected card.
2. Insert the card into the Dreamcatcher's boot slot. Connect its USB OTG port to your computer and power on the board.
3. Wait for the Linux USB serial device to appear. On a Linux host, look under `/dev/serial/by-id/` or for `/dev/ttyACM0`. Open the port at **115200 baud, 8N1, no flow control**, then press Enter.
4. The first login is `root` with the initial password `1234`. Follow the first-login prompts to set your own password.

Wi-Fi credentials are configured locally. The image includes the Debian `rtl-sdr` packages and installs them offline on first boot.

## Updating the Dreamcatcher OS

The image mounts the boot partition at `/boot`, so APT updates the kernel and initramfs where U-Boot loads them. The Olimex U-Boot package is pinned to protect the original Dreamcatcher bootloader.

Run these as root:

```sh
apt update
apt upgrade
telinit 6
```

After reconnecting, run `uname -r` to verify the running kernel.

## Selecting the Dreamcatcher 2.03 RF input

```sh
dreamcatcher-rf status
sudo dreamcatcher-rf bypass   # LNA_BYPASS
sudo dreamcatcher-rf lna      # LNA_IN
```

The 2.03 starts in `LNA_BYPASS` by default. These commands are only for the Dreamcatcher 2.03 RF hardware.

## Applications tested on the Dreamcatcher 2.03

These third-party projects have been tested on ProjectDream and are not bundled with the OS image.

- [OpenWebRX+](https://github.com/luarvique/openwebrx) — Web-based SDR receiver. Analog FM reception worked after tuning the settings; digital voice decoding remains unverified.
- [TrainTap](https://github.com/trickv/traintap) — Railroad telemetry monitoring with the RTL-SDR. Train signals were successfully detected, but CPU usage was relatively high.
- [OpenWXSDR](https://github.com/DL2MF/OpenWXSDR) — Weather balloon (radiosonde) tracking. Successful telemetry decoding and SondeHub uploads; scanner tuning is ongoing.

## Credits and licensing

- The base system comes from the [Armbian community builds](https://github.com/armbian/community) and [Debian](https://www.debian.org/).
- The original SPL and U-Boot binaries were extracted from Outernet's Dreamcatcher 2.03 SD image. They identify as `U-Boot 2017.03-armbian`. The corresponding source and board build files for that exact binary have not been located. [U-Boot licensing](https://github.com/u-boot/u-boot/blob/master/Licenses/README)
- Bundled components retain their respective licenses and copyright notices.
