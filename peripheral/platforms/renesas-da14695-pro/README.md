# Renesas DA14695 Development Kit Pro, Secure GATT

Use the same Zephyr v4.4.1 Arm build environment, Renesas HAL, eZFlashCLI installation, and daughterboard checks as Basic GATT. The setup is documented in the sibling `bluejoule-gatt` checkout at `peripheral/platforms/renesas-da14695-pro/README.md`. Set `build.renesas` and `load.renesas` in this project's `peripheral/environments.local.json`.

From Git Bash, build Secure GATT in its own checkout:

```bash
cd /c/Users/bob/work/bluejoule-gatt-secure/peripheral
export ZEPHYR_EXTRA_MODULES="$(cd ../../bluejoule-gatt/peripheral && pwd -W)/build/renesas-deps/hal"
/c/tools/python/python.exe -B build.py renesas-da14695-pro
```

The Secure binary is `build/renesas-da14695-pro/zephyr/zephyr.bin` in this checkout. Replace `SERIAL` with the Pro kit's onboard J-Link serial. Review the dry run and remove `--dry-run` to flash.

```bash
/c/tools/python/python.exe -B load.py renesas-da14695-pro --probe SERIAL --dry-run
```
