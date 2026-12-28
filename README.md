<p align="center">
    <img src="assets/banner.webp" alt="senzawa27-performance banner" />
</p>


# senzawa27-performance kernel — Redmi Note 13 4G NFC (sapphiren)

**Built & maintained by senzawa27**

> **The next generation of Zepharo, more cool, more fast, upstreamed.**
> Built by **senzawa27** on the proven Zepharo R10 base, BakaSU/SuSFS upstreamed, phone-tested on sapphiren. No benchmark-proven gain over R10 is claimed.

Custom performance kernel for **sapphiren** (Redmi Note 13 4G NFC), based on Zepharo R10 with **BakaSU + SuSFS v2.4.0**.

This custom kernel for Redmi Note 13 4G NFC (**sapphiren**) targets the unified SM6225 / Snapdragon 685 family, which also includes sapphire, topaz, and tapas, with sapphiren as the primary, phone-tested device. It provides KernelSU-family root through BakaSU with SuSFS, for users on Android 13, Android 14, Android 15, Android 16, and Android 17 (phone-tested on Android 17).

- 📦 **Latest release:** [senzawa27-performance R10 — sapphiren](https://github.com/senzawa27/kernel_msm-5.15/releases/tag/senzawa27-performance-r10-20261227)
- ✅ **Phone-tested:** booted on sapphiren running Android 17; BakaSU 35353 / UAPI 7 and SuSFS v2.4.0 shown working in the manager.

## Supported devices

- **sapphiren** — Redmi Note 13 4G NFC (primary, phone-tested)
- Unified SM6225 family note: sapphire (Redmi Note 13 4G), topaz, and tapas (Redmi Note 12 4G) share the SM6225 / Snapdragon 685 platform; this build is phone-tested only on sapphiren, so results on other devices are not guaranteed.

## Features

- Linux `5.15.216-senzawa27-performance-gd246c8c17548`
- Zepharo R10 base 5.15.216
- `unified_defconfig`, HZ 300 (300Hz), O3, full LTO, clang r614150 (23.0.1)
- BakaSU built-in (KernelSU-family root) with SuSFS v2.4.0 in the KSU variant
- Baseband-Guard (BBG) LSM built-in — protects modem/persist partitions from root-shell writes
- AnyKernel3 boot-only flashable ZIP — only the boot partition is touched
- Volume Down = KSU variant, Volume Up = non-KSU variant
- schedhorizon governor and Kprofiles
- Boeffla wakelock blocker
- SSG I/O scheduler
- LZ4KD zram
- Westwood/BBR TCP
- Baseband-Guard in both variants

## Root

Choose the variant with the volume keys in recovery:

- **Volume Down — KSU:** BakaSU v1.0.0-591cb528, version code **35353**, UAPI **7**, with SuSFS **v2.4.0** (inline hook)
- **Volume Up — non-KSU:** no root built in; patch `init_boot` yourself for your manager of choice (SuSFS is not included in this variant)
- **Manager:** BakaSU v1.0.0 build 35341 or newer (UAPI 7). The SuSFS module must be v2.4.0-compatible.

## Download

Download the latest release: [senzawa27-performance R10 — sapphiren](https://github.com/senzawa27/kernel_msm-5.15/releases/tag/senzawa27-performance-r10-20261227)

## How to flash

1. Download the flashable ZIP from the [latest release](https://github.com/senzawa27/kernel_msm-5.15/releases/tag/senzawa27-performance-r10-20261227).
2. Back up `boot`, `init_boot`, `vendor_boot`, `dtbo`, and `recovery` off-phone first, and keep a fastboot/recovery rescue ready.
3. Disable modules before flashing; re-enable them a few at a time afterwards.
4. Flash the ZIP in OrangeFox — **Volume Down** for the BakaSU variant, **Volume Up** for the non-KSU variant. Only the boot partition is touched; `dtbo` and `vendor` are left alone.
5. After booting, verify `cat /proc/version`, the manager tabs, and Wi-Fi, signal, camera, touch, NFC, and charging.

## Warning

⚠️ Flash at your own risk. Back up boot/init_boot first, disable modules before flashing, and flash at your own risk. This kernel is phone-tested on sapphiren running Android 17, but results on other setups are not guaranteed. Back up your stock boot images first and keep a fastboot/recovery rescue ready. You are responsible for anything that happens to your device.

## Credits

- **senzawa27** — built & maintained by senzawa27
- **Zepharo / belowzeroiq** — Zepharo kernel base
- **BakaSU** — root solution
- **SuSFS** (simonpunk) — SuSFS
- **AnyKernel3** — flashable ZIP installer
