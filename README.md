# ZMK firmware for Starship rev.2

[ZMK](https://zmk.dev) shield and keymap for [Starship rev.2](https://github.com/rien-et-la-reine/starship-rev2), a split 36 key keyboard with two nice!nanos. Every key has its own pin, with no matrix and no diodes.

**Not tested yet.** The boards haven't been built, so this has never run on a real keyboard. It doesn't work on rev.1, which uses a matrix.

## What's here

- `boards/shields/starship_rev2` is the keyboard: its pins, layout and default keymap.
- `config/starship_rev2.keymap` is the keymap that gets built. Edit this one.
- `config/starship_rev2.conf` has the settings, such as sleep.
- `build.yaml` lists what GitHub builds.

## Building and flashing

For each half:

1.  Connect it over USB.
2.  Double click its reset button. It should show up as a USB drive.
3.  Copy the matching `.uf2` file onto it: `starship_rev2_left` or `starship_rev2_right` (or `settings_reset`).
3a. If reflashing flash with `settings_reset` on both halves first.

The left half is central, right is peripheral, might add a dongle later, not sure yet.

## ZMK Studio

[ZMK Studio](https://zmk.studio) support enabled. The unlock key is on the `num` layer, on the right half's outermost key (`'` on the base layer).

## License

[MIT](LICENSE)
