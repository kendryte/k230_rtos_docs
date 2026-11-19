# Power Management (PM) Tool

## Introduction

The PM tool is used to validate the K230 `/dev/pm` userspace interface. It can query and set the DVFS governor and profiles, view thermal control settings, and validate clock or power-domain votes.

For firmware configuration and product low-power processes, see [K230 Low-Power Configuration](../../advanced_development_guide/how_to_use_low_power.md).

## Code Location

- `src/rtsmart/examples/peripheral/pm`

## Build Method

First, run `make rtsmart-menuconfig` in the SDK root directory on the build host and enable the following kernel options:

```text
RT-Thread Components
  Device Drivers
    [*] Using Power Management device drivers

Drivers Configuration
  InterDriver
    [*] Enable K230 DVFS policy layer and /dev/pm
```

The corresponding configuration names are `RT_USING_PM` and `K230_PM_DVFS`. After saving and exiting, run **`make menuconfig`** and enable the tool build options:

```text
[*] RT-Smart UserSpace Examples Configuration
  [*] Enable build peripheral examples
    [*] Enable Build pm
```

This example menu requires `CanMV Components Configuration` (`SDK_ENABLE_CANMV`) to be disabled. See [K230 Low-Power Configuration](../../advanced_development_guide/how_to_use_low_power.md) for the complete configuration and save instructions.

After saving, rebuild and [flash the firmware](../../userguide/how_to_flash.md) on the build host:

```shell
make clean
make
```

## Running the Tool

Run the following commands in the RT-Smart console on the development board:

```shell
cd /sdcard/app/examples/peripheral
./pm.elf help
```

Query domains, governors, and available profiles for the CPU or KPU:

```shell
./pm.elf domains
./pm.elf governors
./pm.elf profiles cpu
./pm.elf profiles kpu
```

Enable dynamic CPU frequency scaling based on load and set the KPU to the lowest profile:

```shell
./pm.elf governor set cpu auto
./pm.elf governor set kpu energysaving
```

Select a fixed CPU profile:

```shell
./pm.elf governor set cpu manual
./pm.elf profile set cpu 5
./pm.elf freq cpu
```

Profile 0 is the highest frequency, and the last profile is the lowest frequency. The profile table may vary between SDK versions, so always run the `profiles` query before selecting an index. The `auto` governor currently supports only the CPU domain.

Governors and profiles are runtime settings and are not saved after a reboot. Thermal protection may also limit the actual frequency below the selected profile.

## Clock and Power Validation

The `clock` and `power` commands operate reference-counted votes, with the count shared by the domain. Exiting the tool does not automatically revoke them. Each `on` must have a corresponding `off`:

```shell
./pm.elf clock kpu on
./pm.elf power kpu on
./pm.elf power kpu off
./pm.elf clock kpu off
```

These commands are intended only for validation when no AI tasks are running. `off` only decrements the vote by one and does not guarantee that the hardware will shut down immediately; running `off` again when the vote count is zero returns a busy error. Normal applications should request and release resources through the AI and MPP APIs.
