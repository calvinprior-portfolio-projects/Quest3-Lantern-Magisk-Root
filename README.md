# Quest 3 One-Click Runtime Root — Lantern + Magisk

An unofficial Windows launcher for Rootbeer Group’s Lantern exploit and Singularity Magisk.

## Supported version

- Device: Meta Quest 3 (`eureka`) only
- Verified headset build: `53145330025800520`
- Required kernel: `5.10.252-g6deb404545b9`

Other Quest 3 builds using that exact kernel may work, but they are untested. Quest 3S and other kernel versions are not supported by this package. The launcher checks compatibility before making changes.

## Requirements

- Windows PC
- USB cable
- Meta Quest 3 with Developer Mode and USB debugging enabled

ADB is included; no separate installation is required.

## How to root

1. Download and extract the entire `Quest3-Root` ZIP.
2. Keep all files and folders together.
3. Connect the Quest 3 to your PC by USB.
4. Wake the headset and accept the USB debugging prompt.
5. Open the extracted folder and double-click `Root Quest 3.cmd`.
6. Wait for: `SUCCESS: Magisk root is active (uid=0)`.

Do not unplug or reboot the headset during rooting. ADB may reconnect once.

## Important limitations

- This is runtime root, not permanent boot-image root.
- Root clears whenever the headset reboots.
- Run `Root Quest 3.cmd` again after each reboot.
- The launcher keeps headset firmware updates blocked to preserve compatibility.
- App and store updates are unaffected.
- No downgrade, factory reset, bootloader unlock, or system-partition modification is required.

If rooting fails, do not repeatedly retry during the same boot. Reboot once, then try again. A `root-failure.log` file may be created for troubleshooting.

## Credits

This is an unofficial convenience wrapper, not a new exploit.

Lantern root and Rootbeer payload: [Rootbeer Group](https://github.com/mlsplays/ROOTBEER-Lantern)

Runtime Magisk: Singularity Magisk

feel free to support me on kofi 
ko-fi.com/calvinprior
