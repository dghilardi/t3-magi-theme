# T3 Code — MAGI System Theme

A dark theme for **T3 Code** inspired by the **MAGI / NERV** command consoles from *Neon Genesis Evangelion*: deep CRT black, NERV phosphor amber, responsive A.T. Field hex-mesh with a central reading scrim, `MAGI-01` schematic on empty threads, *Synchro Rate* telemetry styling for native Thread Details meters, an animated braided *Harmonics* oscilloscope with organic chromatic desync, and a hybrid terminal chat aesthetic.

## Quick Install

1. Copy the contents of [`magi-system.json`](./magi-system.json).
2. In **T3 Code**, open **Settings → Themes → Import theme** and paste the JSON.

Alternatively, copy the file directly into your T3 Code themes directory:

```bash
mkdir -p ~/.t3/userdata/themes
cp magi-system.json ~/.t3/userdata/themes/magi-system.json
```

Then select **MAGI System** in **Settings → Themes**.

## Rolling Back to a Previous Version

Every iteration is tagged in Git (you can restore any version without modifying your checkout):

```bash
git tag -l
git show v9.1:magi-system.json > ~/.t3/userdata/themes/magi-system.json
```

## Accessibility & Motion

All atmospheric animations (composer focus sweep, braided harmonics oscilloscope, phosphor print-in, and CRT caret) automatically stop when `prefers-reduced-motion: reduce` is enabled.

## License

MIT — see [LICENSE](./LICENSE).
