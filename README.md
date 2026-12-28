# gigabyte-laptop-wmi for Gigabyte Gaming laptops

A Linux kernel driver for the **Gigabyte Gaming** laptops from 2025 on, such as the
GAMING A16. It gives Linux the fan, GPU power, battery and hotkey controls that
otherwise need Gigabyte's own software on Windows.

It is experimental. It writes to the laptop's own controller, so read
[USAGE.md](USAGE.md) before changing settings.

## Is this the right driver for you?

| You have | Use |
|---|---|
| A Gigabyte Gaming laptop from 2025 on, and you want the desktop and GiMate key features | **this driver** |
| A Gigabyte GAMING A16, and you only want the basic fan, charging and GPU power controls | [JoseLopez36/gigabyte-laptop-wmi-A16](https://github.com/JoseLopez36/gigabyte-laptop-wmi-A16), validated by its author on the A16 CWH |
| Another Gigabyte laptop, such as an AERO or AORUS, or you want the original driver | [tangalbert919/gigabyte-laptop-wmi](https://github.com/tangalbert919/gigabyte-laptop-wmi), the original this one is based on. Its README lists the supported models |
| A Gigabyte G5, G7 or other Gaming model from 2024 or earlier | [clevo-keyboard](https://github.com/wessel-novacustom/clevo-keyboard/tree/master), because those are rebadged Clevo laptops |

Install only one of these at a time. They control the same hardware.

## Which laptops

- **Tested:** GAMING A16 5TH (SKU `GA65TH`, Ryzen 7 170, RTX 5050) on Fedora.
- **Expected to load, not tested:** other laptops that report the product family
  `GIGABYTE GAMING`. The driver leaves out some controls, such as the charge
  threshold and keyboard backlight, when the firmware does not have them. Other
  models may still behave differently, so check each control before relying on it.

To see what yours reports:

```sh
cat /sys/class/dmi/id/product_family /sys/class/dmi/id/product_name
```

The code still recognises the AERO and AORUS models from the original driver, but
they are not tested here. Use the original for those.

## What it does

In both this driver and the A16 one:

- Fan modes, and a turbo mode that runs the fans at full speed
- Charge limit
- GPU power modes, GPU boost and Dynamic Boost
- Fan speed and temperature readings

Only in this driver:

- The **GiMate** key as a shortcut that you can assign
- The **Mode** key (Fn+F7) to step through the fan presets
- The microphone mute key
- The desktop's power profiles, which set the fans and GPU power together
- Fan and GPU power presets that stay put when the power profile changes
- Keyboard backlight and battery charge limit through the desktop's own controls

It does not set custom fan speeds or keyboard colours. The controller on the A16
5TH ignored every fan speed written to it, and its keyboard is a single colour.

## Install

You need `git`, `dkms`, `make`, `gcc` and your kernel's development headers.

```sh
git clone https://github.com/orpheus497/gigabyte-laptop-wmi
cd gigabyte-laptop-wmi
sudo bash scripts/install-dkms.sh
```

With Secure Boot on, the module has to be signed with a key that your laptop
trusts. [INSTALL.md](INSTALL.md) covers that, loading at boot and removing it.

The driver builds on Linux 7.0 and newer. It does not build on 6.12 or older.

## Documentation

| File | What is in it |
|---|---|
| [INSTALL.md](INSTALL.md) | Installing, upgrading and removing the driver |
| [USAGE.md](USAGE.md) | Every control, what it does and how to set it |
| [HWMON.md](HWMON.md) | The fan speed and temperature readings |

## Credits

Based on [tangalbert919's driver](https://github.com/tangalbert919/gigabyte-laptop-wmi).
The GPU power mode, Dynamic Boost and turbo fan controls started from
[JoseLopez36's A16 version](https://github.com/JoseLopez36/gigabyte-laptop-wmi-A16).
