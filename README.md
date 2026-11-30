Forked from: [gczgcz2015/zmk-config](https://github.com/gczgcz2015/zmk-config)

# ZMK Config - Dactyl Manuform 6x5

This repository is a ZMK config repo for a Pro Micro form factor nRF52840 split keyboard compatible with the upstream `nice_nano_v2` board definition.

It currently builds:

- **Settings reset firmware** (for clearing persistent settings):
  - `settings-reset` - for both halves
- **Standard firmware:**
  - `dactyl-6x5-left` - the left half (central)
  - `dactyl-6x5-right` - the right half
- **No-DCDC firmware** (for nRF52840 clones): disables DC-DC converters to prevent bootloops on boards missing external inductors (~50–100% higher active power consumption):
  - `dactyl-6x5-left-no-dcdc` - the left half (central)
  - `dactyl-6x5-right-no-dcdc` - the right half

## Hardware

The custom shield uses the upstream `nice_nano_v2` board target plus a local split shield named `dactyl_6x5`. The matrix is wired like the reference QMK `handwired/dactyl_manuform/5x6` layout, with each half using five rows and six columns (29 keys per half).

- **Diode direction:** `col2row`
- **Split central:** Left half
- **Bluetooth profiles:** 1 host profile configured on the central side
- **Power management:** Idle timeout is 30 seconds; deep sleep timeout is 1 hour

```text
NRF52840 nice_nano_v2
___________________

| Bat- |USB| Bat+ |
| -             - |
| -           GND |
| GND         RST |
| GND           - |
| C5    / \     - |
| C4   /   \   R4 |
| C3  / MCU \  R3 |
| C2  \     /  R2 |
| C1   \   /   R1 |
| C0    \ /    R0 |
| -             - |
| -             - |
-------------------

Keyboard logical layout
       Left (central)                                 Right

       | C5 | C4 | C3 | C2 | C1 | C0 |                | C0 | C1 | C2 | C3 | C4 | C5 |
    R0 | X  | X  | X  | X  | X  | X  |             R0 |  X |  X |  X |  X |  X |  X |
    R1 | X  | X  | X  | X  | X  | X  |             R1 |  X |  X |  X |  X |  X |  X |
    R2 | X  | X  | X  | X  | X  | X  |             R2 |  X |  X |  X |  X |  X |  X |
    R3 | X  | X  | X  | X  | X  | X  |             R3 |  X |  X |  X |  X |  X |  X |
    R4 |    | X  | X  | X  | X  | X  |             R4 |  X |  X |  X |  X |  X |    |

Keyboard physical layout (RC)
      Left (central)                                 Right

      | 05 | 04 | 03 | 02 | 01 | 00 |                | 00 | 01 | 02 | 03 | 04 | 05 |
      | 15 | 14 | 13 | 12 | 11 | 10 |                | 10 | 11 | 12 | 13 | 14 | 15 |
      | 25 | 24 | 23 | 22 | 21 | 20 |                | 20 | 21 | 22 | 23 | 24 | 25 |
      | 35 | 34 | 33 | 32 | 31 | 30 |                | 30 | 31 | 32 | 33 | 34 | 35 |
      |    |    |    | 43 | 42 | 41 |                | 41 | 42 | 43 |    |    |    |
      |    |    |    |    | 44 | 40 |                | 40 | 44 |    |    |    |    |
```

## Keymap & Shortcuts

![zmk-studio-layout](https://github.com/stephan-razin/zmk-config-dactyl-6x5/raw/main/img/zmk-studio-layout.png)

- **Bluetooth reset (clear bond):** `` ` `` + `` \ `` (outermost top and bottom keys on the left half)
