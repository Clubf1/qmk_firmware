# Vial keymap with LED indicators for W1-AT

| LED | Pin | Lights up when |
| --- | --- | --- |
| Num Lock | B3 | Num Lock is on |
| Caps Lock | B6 | Caps Lock is on |
| Scroll Lock | A15 | Scroll Lock is on |
| Layer 1 | A14 | Layer 1 is active |
| Kana | A13 | Layer 2 is active |

This keymap needs the Vial fork of QMK. Upstream QMK does not have `VIAL_ENABLE`, so a build in this repository works with VIA but not with Vial.

## Build

Tested with vial-qmk commit `dd43959ae5c08d8a28d38a1acf7b04e86b14a344`. From a vial-qmk checkout with submodules:

    cp -r <this repository>/keyboards/geonworks/w1_at/keymaps/vial_led keyboards/geonworks/w1_at/keymaps/
    make geonworks/w1_at:vial_led

## Flash

Every build has a new random build ID, so the first start after flashing resets the keymap stored in the keyboard. Save it first in Vial (File > Save current layout), and load it again after flashing.

Hold Escape while plugging in the keyboard to enter the bootloader, then flash `geonworks_w1_at_vial_led.bin` with QMK Toolbox.
