# ZMK Split Keyboard Firmware Configuration (Cradio / Sweep)

Custom **ZMK** wireless mechanical split-keyboard firmware configuration for the **Cradio / Ferris Sweep** layout, built with automated cloud compilation via **GitHub Actions**.

---

## How It Was Built

- **Keymap & Behavior Config (`config/cradio.keymap`, `config/cradio.conf`):** Defines custom layers, combos/hold-tap behaviors, and Bluetooth/power settings for the split wireless controller.
- **West Manifest & Matrix (`config/west.yml`, `build.yaml`):** Pins upstream ZMK module dependencies and target board/shield pairs for firmware builds.
- **Automated CI Pipeline (`.github/workflows/build.yml`):** Delegates every push, pull request, or manual `workflow_dispatch` to `zmkfirmware/zmk`'s reusable `build-user-config.yml` workflow, producing flashable `.uf2` firmware artifacts automatically without requiring a local Zephyr toolchain.