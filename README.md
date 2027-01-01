# BCM47765 GNSS (GPS) driver for Linux

Carries data to and from the Broadcom BCM47765 GNSS receiver on SPI, as in the Google Pixel 8 and Pixel 8 Pro. It shows up as `/dev/gnss0` with the type `BCM`.

**It does not give a position on its own.** The receiver needs a program that loads its firmware and computes the position, and the only known ones are closed programs from Broadcom.

**It works on a Pixel 8.** The receiver answers the version request without any firmware:

```
ASIC 0x054776a0, ROM 0x00063c3b, patch level 0
```

With Broadcom's programs from the phone's own Android the firmware was loaded through `/dev/gnss0` at every one of more than 20 starts, the receiver gave sentences every second, and the first position came after 61 seconds at a window. 16 sleeps in a row went well, with the programs stopped before each. These programs are not part of this repository and must not be shared.

The driver does not stop the receiver for a system sleep. Close `/dev/gnss0` before, or data is lost.

A USB 3 cable to a computer hides most satellites: 1 instead of 5 to 8 in the same place. Unplug it to test the reception.

The Pixel 8 Pro has the same wiring in Google's device tree, but nobody has tested it.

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

Made with AI assistance (Claude Opus 5.6) and tested on a Pixel 8.
