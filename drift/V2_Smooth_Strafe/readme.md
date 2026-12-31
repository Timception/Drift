# DRIFT Keyboard by Timception

DRIFT Keyboard is a 68-key Staggered Ortholinear Split Keyboard made by [Timception](https://github.com/timception).

It uses the RP2040-Zero, has two oleds and encoders.

Tested to be working with Vial 0.7.1

VIAL Firmware GUI can be found here:  [get.vial.today](https://get.vial.today/)

Quantum Mechanical Keyboard Firmware (VIAL Version) - [QMK fork with Vial-specific features](https://github.com/vial-kb/vial-qmk)

## Smooth Strafe version

- If you hold `A` and press `D` (or the other way around), the newest key wins. When you let go of it, the first key takes over again if you are still holding it.
- Pressing either encoder mutes the sound.
- This version has no songs, beeps or Music Mode. They are still in `V2.4` and the older versions.

| Layer | How to reach it | What is on it |
|-------|-----------------|---------------|
| 0 | Default | Normal typing |
| 1 | Hold `MO(1)` (left thumb) | F1 to F12, arrow keys, bootloader (top left key) |
| 2 | Hold `MO(2)` (right thumb) | F1 to F11, mouse keys, bootloader (top right key) |
| 3 | Hold `MO(3)` (left of Tab) | Empty, for your own keys |

> Save your layout in Vial before you flash new firmware. Flashing should reset the keymap to the default.

=====================================================================

Use this command line to flash the left side:
qmk flash -kb keyboard/folder/location -km vial -bl uf2-split-left



Use this command line to flash the right side:
qmk flash -kb keyboard/folder/location -km vial -bl uf2-split-right