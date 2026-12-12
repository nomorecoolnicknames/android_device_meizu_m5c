# Meizu M5c (m5c)

> Historical copy. The maintained branch is [ReMeizu/android_device_meizu_m5c · lineage-20.0](https://github.com/ReMeizu/android_device_meizu_m5c/tree/lineage-20.0).

Device tree for the Meizu M5c for LineageOS 20.0.

## Specifications

| | |
| --- | --- |
| SoC | MediaTek MT6737M |
| CPU / GPU | Cortex-A53 (arm64) / Mali |
| Display | 720 x 1280 |
| Kernel | Linux 4.9, `m5c_defconfig` |
| Codenames | m5c, M710H |

## Status

- Display and touch: working
- Cameras: rear and front take photos
- Mobile network: LTE data, SMS sending, USSD and outgoing calls working; SMS receiving and incoming calls untested
- VoLTE: off until the IMS stack starts on its own (with the IMS properties on and IMS not running, the MediaTek RIL blocks every request)
- Wi-Fi: scanning works; association untested. Bluetooth: turns on; pairing and audio untested
- Sensors (20 registered), Power HAL and thermal HAL: working; GPS fix untested
- Audio: output partially working, listening untested; microphone recording not working
- SELinux: enforcing in this tree, not yet validated on the device; deep suspend and battery life: not measured

## Building

This revision expects a separate IMS tree. For a new build, use the
[ReMeizu M5c manifest](https://github.com/ReMeizu/android_local_manifests_meizu/blob/lineage-20.0/meizu_m5c.xml)
and [device instructions](https://github.com/ReMeizu/android_device_meizu_m5c#building)
together. The maintained tree uses the IMS service from the common project.

## License


Based on Android, CyanogenMod / LineageOS and MediaTek device support; contributors are retained in Git history.
Original copyright and license notices are kept.
