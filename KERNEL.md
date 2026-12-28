# Kernel compatibility

Which kernel functions this driver calls, what is changing about them, and what
each kernel version needs. Checked against the kernel source on 29 December 2026.

**Short version:** the driver needs no change for Linux 7.3 or 7.4. Linux 7.5
renames one function, and the driver already handles that. Three calls it uses
are deprecated, all three still work, and no removal date was found for them.

## Deprecated and dropped

| Word | Meaning | What happens to this driver |
|---|---|---|
| **Deprecated** | The function still exists and still works. The kernel developers advise against it and may remove it later. | Nothing. It builds and runs as before. These functions carry only a comment, so there is no build warning either. |
| **Dropped** (removed) | The function is gone. | The driver stops compiling until it calls something else. |
| **Renamed** | The function works the same under a new name. If the old name is not kept, this is the same as dropped for code that uses it. | The driver stops compiling until it uses the new name. |

## What each kernel needs

| Kernel | Change that matters here | Needed | Checked how |
|---|---|---|---|
| 7.3 | none | nothing | Built on Fedora 45's 7.3.11 by the build checks |
| 7.4 | `wmi_has_guid()` becomes deprecated | nothing | Compiled against the 7.4 source |
| 7.5, not released yet | `devm_battery_hook_register()` is renamed to `devm_acpi_battery_hook_register()`, and the old name is not kept ([commit](https://github.com/torvalds/linux/commit/e8303c339ce44780b6ab40c0cf51836c426a415f)) | already handled at the top of `gigabyte-laptop.c` | Compiled against the development source with its version set to 7.5 |

"Compiled" means that the code builds. It has not been run on the laptop on 7.4
or 7.5. Development for 7.5 was still open on that date, so check again once
7.5-rc1 is out. A development tree that has the rename but still calls itself
7.4 does not build this driver. Released kernels are not affected.

The driver does not build on 6.12 or older. It does build on 7.0.

## Deprecated calls the driver uses

| Call | What the driver uses it for | Deprecated since | Its replacement |
|---|---|---|---|
| `wmi_evaluate_method()` | Every read (`WMBC`) and every write (`WMBD`) to the firmware | Marked in 6.6, not yet in 6.1 | `wmidev_invoke_method()`, or `wmidev_invoke_procedure()` for a command that returns nothing |
| `wmi_has_guid()` | Checking at load that the laptop has both firmware interfaces | [7.4](https://github.com/torvalds/linux/blob/v7.4/drivers/platform/wmi/core.c#L803) | `wmidev_exists()`, new in 7.4 |
| `.notify` in `struct wmi_driver` | Receiving the hotkey events | [7.0](https://github.com/torvalds/linux/blob/v7.0/include/linux/wmi.h) | `.notify_new` |

`wmidev_evaluate_method()` looks like the replacement for the first one and is
not. It has been [deprecated too](https://github.com/torvalds/linux/blob/v7.4/drivers/platform/wmi/core.c#L308)
since 7.0.

The kernel's [WMI driver guide](https://github.com/torvalds/linux/blob/v7.4/Documentation/wmi/driver-development-guide.rst)
forbids the old calls in *new* WMI drivers in the kernel. It says itself that many
older drivers still use them.

## Keeping every feature when the old calls go

Nothing is lost today, and nothing has to change today. If a later kernel drops
one of the three, the driver fails to **build** on that kernel. It does not run
with a feature silently missing. There are two places to see it:

- the `Compile the driver` build check, which uses the newest Fedora kernel and
  runs on every push
- the DKMS build after a kernel update. The previous kernel still has its working
  module, so it can be picked in the boot menu.

The move to the new calls is a real change to how the driver reaches the
firmware, and needs testing on the laptop:

1. **The driver has to bind to the firmware interfaces.** The new read and write
   calls take a device, not an ID string, so the driver would register for the
   `WMBC` and `WMBD` interfaces the way it already does for hotkey events.
2. **Feature detection would break if it were swapped line for line.** The driver
   tells a feature that exists from one that does not by the *type* of the reply:
   a number means that it exists, and a data block means that the firmware just
   sent the question back. `wmidev_invoke_method()` turns every number into a
   four-byte block ([source](https://github.com/torvalds/linux/blob/v7.4/drivers/platform/wmi/marshalling.c)),
   and the question is also four bytes, so the two look the same. That check
   decides whether these appear: charge limit, keyboard backlight, battery cycle
   count, USB charging and the light sensor. It needs a new test first. One idea,
   not tried yet, is to ask twice with different values, because only a missing
   feature sends both back.
3. **Older kernels.** `wmidev_exists()` is not in 7.3 or older, and
   `wmidev_invoke_procedure()` is not in 7.0. Supporting those kernels as well
   needs a version check around each.

## Checking this again

For a new kernel version, look for `deprecated` in
`drivers/platform/wmi/core.c` and `include/linux/wmi.h`, and for the function
names above and in `gigabyte-laptop.c`. Then build with `make W=1`.
