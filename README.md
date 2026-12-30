# ZMK firmware for Starship rev.2

[ZMK](https://zmk.dev) shield and keymap for [Starship rev.2](https://github.com/rien-et-la-reine/starship-rev2), a split 36 key keyboard with two nice!nanos. Every key has its own pin, with no matrix and no diodes.

**Not tested yet.** The boards haven't been built, so this has never run on a real keyboard. It doesn't work on rev.1, which uses a matrix.

## What's here

- `boards/shields/starship_rev2` is the keyboard: its pins, layout and default keymap.
- `config/starship_rev2.keymap` is the keymap that gets built. Edit this one.
- `config/starship_rev2.conf` has the settings, such as sleep.
- `build.yaml` lists what GitHub builds.

It's pinned to ZMK v0.3 in `config/west.yml` and `.github/workflows/build.yml`. Change both together.

## Building and flashing

GitHub builds the firmware on every push. Open the latest run under Actions and download `firmware`. For each half:

1. Connect it by USB.
2. Double tap its reset button. It shows up as a USB drive.
3. Copy the matching `.uf2` file onto it: `starship_rev2_left` or `starship_rev2_right`.

The left half is the main one, so that's the half that connects to your computer. If the halves don't find each other, put `settings_reset` on both, then flash them again.

These builds are for the nice!nano v2. For a v1, change `nice_nano_v2` to `nice_nano` in `build.yaml`.

## ZMK Studio

The left half is built with [ZMK Studio](https://zmk.studio) support. The unlock key is on the `num` layer, on the right half's outermost key (`'` on the base layer).

## License

[MIT](LICENSE)
