# fw16-mux

Switch the internal display of the **Framework Laptop 16** between the integrated GPU
(Radeon 780M) and the **RX 7700S graphics module** on Linux, with no custom kernel.

With the panel on the dGPU, the desktop and games render on the RX 7700S and go straight
to the panel, with no PRIME copy through the iGPU. Windows calls this "Automatic Display
Switch". On Linux, amdgpu and vga_switcheroo cannot do it yet.

> **Warning: experimental.** This writes to the embedded controller and unbinds a GPU
> from its driver while the system runs. It was developed and tested on one machine.
> Bugs in earlier versions hung the display and needed a hard reset. Use it at your own
> risk. The EC sets the MUX back to the iGPU on every reboot, so a reboot always gets you
> a working panel back.

## Requirements

- Framework Laptop 16 with the Radeon RX 7700S graphics module (PCI `1002:7480`)
- `amdgpu` driver for both GPUs, systemd, Python 3
- GNOME on Wayland with GDM. The dGPU is made Mutter's primary GPU through the udev
  tag `mutter-device-preferred-primary`. KDE Plasma and other desktops are not supported yet.
- **Kernel lockdown must be off** (see [Secure Boot and kernel lockdown](#secure-boot-and-kernel-lockdown)).
  `/sys/kernel/security/lockdown` must read `[none]`.
- For the tray app: GTK 3, PyGObject, `libayatana-appindicator` or `libappindicator-gtk3`,
  and on GNOME the *AppIndicator and KStatusNotifierItem Support* extension.

## Compatibility

| Setup | Status |
|---|---|
| FW16 1st gen (Ryzen 7040) + RX 7700S, GNOME/GDM | **works** (tested) |
| FW16 1st gen + RX 7700S, KDE Plasma (KWin/SDDM) | **not supported yet.** The switch itself would run, but KWin ignores Mutter's udev tag and needs its own primary-GPU setup (`KWIN_DRM_DEVICES`). Untested. |
| FW16 2nd gen (Ryzen AI 300) + RX 7700S | untested. The EC firmware differs; the tool checks the EC signature and the module-present bit and refuses if they don't match. |
| Any FW16 + RTX 5070 module | **not supported.** The tool only acts on the RX 7700S and leaves the panel on the iGPU otherwise. The 2nd-gen platform offers NVIDIA-only, hybrid and Advanced Optimus modes in the firmware setup. |
| No graphics module / expansion bay shell | the tool does nothing |

## Install

```sh
git clone https://github.com/psierra117/FW16_MUX_LINUX.git && cd FW16_MUX_LINUX
sudo ./fw16-mux install
```

This installs:

| Path | What |
|---|---|
| `/usr/local/bin/fw16-mux` | the tool |
| `/etc/systemd/system/fw16-mux.service` | applies the stored choice at boot, before GDM |
| `/etc/systemd/system/fw16-mux-confirm.service` | confirms a dGPU boot when you log in |
| `/usr/local/bin/fw16-mux-tray` | tray app |
| `/usr/share/polkit-1/actions/org.fw16mux.policy` | lets the tray run `fw16-mux` after a password prompt |
| `/etc/xdg/autostart/fw16-mux-tray.desktop` | starts the tray at login |

`sudo fw16-mux uninstall` removes all of it. The stored state in `/var/lib/fw16-mux` is kept.

## Usage

### Tray

The tray icon shows `iGPU` or `dGPU`. The menu can:

- **Switch to … now.** This ends the GNOME session, so save your work first.
- **From next boot: use …** stores the choice for the next boot only.
- show the status and the log.

### Command line

```sh
fw16-mux status                    # current state (run with sudo to read the EC too)
sudo fw16-mux set dgpu             # switch now (ends the GNOME session!)
sudo fw16-mux set igpu             # switch back now
sudo fw16-mux set dgpu --boot      # only store the choice; applied at the next boot
sudo fw16-mux ok                   # confirm a dGPU switch without logging in
```

During a switch **the panel is black for 10-20 seconds**. Don't press anything. The
power button shuts the laptop down. The GDM login screen appears afterwards.

## Safety net

- **Confirmation:** every switch to the dGPU counts only after a graphical login on the
  panel, or after `fw16-mux ok`. If the machine restarts first (crash, hang, watchdog,
  hard reset), the next boot falls back to the iGPU and stores iGPU as the choice.
- **Watchdog:** if a switch takes longer than 2 minutes, or a runtime switch is not
  confirmed within 5 minutes, the tool syncs and reboots through SysRq.
- **Escape hatch:** add `fw16mux=igpu` to the kernel command line in your boot loader menu.
  That boot stays on the iGPU.
- The choice persists in `/var/lib/fw16-mux/target`. The EC resets the MUX to the iGPU
  at every power cycle, and `fw16-mux.service` switches it again before GDM starts.

## How it works

The FW16 has an eDP MUX that the EC controls. The firmware exposes it as a Microsoft
DisplayMux ACPI device (`\_SB.MUX1`, `_HID MSFT0007`). Its `DMCF` method writes the
request bits of byte `0x150` in the EC shared memory. The Framework EC firmware
(`gpu.c`, `gpu_smart_access_graphic`) polls that byte every 10 ms:

| Bit | Meaning |
|---|---|
| 0 | request: MUX to APU (iGPU) |
| 1 | request: MUX to dGPU |
| 2 | current MUX state (1 = dGPU) |
| 3 | graphics module present |

On this platform the EC memory map is at I/O port `0xE00`, so byte `0x150` is port
`0xF50`. The tool first checks the `"EC"` signature at `0xE20`.

Flipping the MUX alone is not enough, because neither amdgpu instance re-detects the
panel. The sequence that works:

**iGPU → dGPU**

1. Stop GDM and any services that keep the dGPU open.
2. Blank the iGPU framebuffer, force the iGPU eDP connector off, and wait for the panel power cycle.
3. Write a udev rule that tags the dGPU as Mutter's preferred primary GPU.
4. Unbind the dGPU from amdgpu, flip the MUX through the EC, then bind the dGPU again.
   amdgpu probes the eDP as it does at boot and finds the panel.
5. Start GDM.

**dGPU → iGPU**

1. Stop GDM, then force the dGPU eDP off and unbind the dGPU.
2. Flip the MUX to the iGPU.
3. Run a full off/on cycle on the iGPU eDP. The tool checks link training in dmesg and in
   debugfs `link_settings`, retries up to 3 times, and as a last resort suspends for 5 s
   (resume retrains the link).
4. Start GDM, then bind the dGPU again so it stays available for PRIME offload.

## Logs

```sh
cat /var/log/fw16-mux.log
journalctl -u fw16-mux -u fw16-mux-confirm -u fw16-mux-switch
```

## Secure Boot and kernel lockdown

**Secure Boot alone is fine.** The tool was tested with Secure Boot on and lockdown
`[none]`.

**Kernel lockdown blocks the tool.** The EC is reached through `/dev/port`, and every
lockdown mode (`integrity` or `confidentiality`) blocks raw port I/O, even for root.
Check it with:

```sh
cat /sys/kernel/security/lockdown     # works:  [none] integrity confidentiality
                                      # blocked: none [integrity] confidentiality
```

Lockdown can come from:

- the kernel command line (`lockdown=integrity`),
- the kernel build (`CONFIG_LOCK_DOWN_KERNEL_FORCE_INTEGRITY` / `_CONFIDENTIALITY`),
  which a command-line change cannot undo,
- some distributions turning it on automatically when Secure Boot is active.

On a lockdown kernel the tool does nothing to the hardware: the panel stays on the iGPU,
the stored choice is kept, and the next boot of a kernel without lockdown applies it again.
The tray shows "Kernel lockdown active: switching is blocked". The RX 7700S still works
there for PRIME render offload (`DRI_PRIME=1`, or "Launch using Discrete Graphics Card"
in GNOME). Only the output goes through the iGPU.

Example: CachyOS' anti-cheat kernel (`linux-cachyos-eac`) forces lockdown at build time,
so the MUX cannot be switched on it. Keep a second kernel without lockdown for MUX use.

**Why there is no kernel module for lockdown systems:** a module could call the firmware
method `\_SB.MUX1.DMCF` instead of using `/dev/port`, and that is allowed under lockdown.
But lockdown kernels usually also enforce module signatures (`CONFIG_MODULE_SIG_FORCE`).
Your own key (MOK or sbctl) is only trusted for modules if the kernel was built with
`CONFIG_INTEGRITY_MACHINE_KEYRING`. Otherwise only the distribution's own build key works.
Check your kernel with:

```sh
zcat /proc/config.gz | grep -E 'MODULE_SIG_FORCE|MACHINE_KEYRING|LOCK_DOWN_KERNEL_FORCE'
```

A DKMS module would only help where `CONFIG_INTEGRITY_MACHINE_KEYRING=y`. It does not
exist yet.

## Tested on

| | |
|---|---|
| Hardware | Framework Laptop 16 (AMD Ryzen 7040 Series), RX 7700S graphics module |
| BIOS | 04.05 |
| Kernel | 7.3.9 (CachyOS `linux-cachyos`), Secure Boot on, lockdown `[none]` |
| Desktop | GNOME Shell 51.2, Mutter 51.2, GDM 51.2, Wayland |
| Python | 3.14 |

Tested to work: switching iGPU → dGPU and back without a reboot, the choice persisting
across reboots, and suspend/resume with the panel on the dGPU. Tested blocked as
designed: booting a lockdown kernel with dGPU chosen (stays on the iGPU, choice kept).

Reports from other machines, BIOS versions and desktops are welcome.

## Known limitations

- Does not work on kernels with lockdown (see above).
- Only GNOME/GDM is handled.
- `lactd.service` is stopped during a switch if it is running, because it keeps the dGPU open.
  Other tools that hold `/dev/dri/*` of the dGPU make the switch fail. The tool then falls
  back to the iGPU.

## License

GPL-3.0-or-later. See [LICENSE](LICENSE).

This project is not affiliated with or endorsed by Framework Computer Inc.
