# BCM47765 GNSS (GPS) driver for Linux

Carries data to and from the Broadcom BCM47765 GNSS receiver on SPI, as in the Google Pixel 8 and Pixel 8 Pro. It shows up as `/dev/gnss0` with the type `BCM`.

**It does not give a position on its own.** The receiver needs a program that loads its firmware and computes the position, and the only known ones are closed programs from Broadcom.

**Not tested on a phone yet.** It only compiles so far. The device tree node is disabled on purpose.

## Files
| File | |
|---|---|
| `bcm-spi.c` | the driver, for `drivers/gnss` |
| `bcm-version.py` | asks the receiver for its version, to see whether the connection works |
| `brcm,bcm47765.yaml` | device tree binding |
| `gs301-shusky-gnss.dtsi` | the pins of the Pixel 8 and 8 Pro |
| `patches/` | what else has to change in the kernel |

The Pixel 8a has another receiver. The driver was made for Linux 7.4 with the Tensor G3 support of [Trijal08/kernel-mainline](https://github.com/Trijal08/kernel-mainline).

## Credits
- The wire format comes from Google's [bcm47765](https://android.googlesource.com/kernel/google-modules/gps/broadcom/bcm47765/) driver, Copyright 2015 Broadcom Corporation
- The structure follows the Kepler GNSS driver in the same kernel
- The type name comes from [OrchardLinux/linux#678](https://github.com/OrchardLinux/linux/pull/678)
- The version request follows [omnipha/linux-samsung-s10-exynos9820](https://github.com/omnipha/linux-samsung-s10-exynos9820)

## License
GPL-2.0. The binding is GPL-2.0-only OR BSD-2-Clause.
