# TP-Link TL-WR840N v6.x support (OpenWrt 19.07)

This source tree includes device definitions for:

- **TL-WR840N v6** (4 MiB SPI flash)
- **TL-WR840N v6.2** (4 MiB SPI flash)

Both devices use the MediaTek MT7628AN (ramips/mt76x8) target. The board DTS files
share the common flash, button, Ethernet, and radio description while retaining
revision-specific LED GPIO assignments.

## Build locally

Install the dependencies listed in the OpenWrt README, then run:

```sh
./scripts/feeds update -a
./scripts/feeds install -a
make menuconfig
```

Select:

- Target System: **MediaTek Ralink MIPS**
- Subtarget: **MT76x8**
- Target Profile: **TP-Link TL-WR840N v6** or **v6.2**

For PPPoE WAN support, include `ppp`, `ppp-mod-pppoe`, and `kmod-pppoe`.
Then build:

```sh
make defconfig
make download -j8
make -j"$(nproc)" V=s
```

## GitHub Actions

Open **Actions → Build TP-Link TL-WR840N v6.x firmware → Run workflow**.
The workflow builds v6 and v6.2 separately and uploads firmware, manifests,
checksums, and a build-information file as artifacts.

The workflow's default package set includes PPPoE support and LuCI. Change the
workflow-dispatch `packages` input to add extra package names.

## Flashing warning

The factory/TFTP recovery image and sysupgrade image are different formats.
Use only the image matching the exact hardware revision and flash size. Do not
flash a v6 image on v6.2 (or the reverse) unless the board identity and image
header have been verified. A successful compile is not proof that a factory
image is accepted by every regional bootloader.
