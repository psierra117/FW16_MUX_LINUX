---
name: KDE test report
about: Results of testing the experimental KDE Plasma support
title: "KDE test: <distribution>, Plasma <version>"
labels: kde, test-report
---

**Did it work?**
- [ ] The login screen appeared on the panel after `set dgpu`
- [ ] After login, the desktop runs on the RX 7700S
- [ ] Switching back with `set igpu` works
- [ ] The choice is applied again after a reboot

What happened (black screen, how long, watchdog reboot, errors):

**Setup**
- Distribution:
- Plasma version (`plasmashell --version`):
- SDDM greeter: Wayland / X11 / don't know
- Session: Plasma Wayland / Plasma X11
- FW16 generation and BIOS version:

**Report**

Run `sudo fw16-mux report > fw16-mux-report.txt` right after the switch (logged in on the
panel), or after the reboot if it failed, read it, and attach the file.

If the panel stayed black, also attach the output of this command from the next boot:
`journalctl -b -1 -u fw16-mux -u fw16-mux-switch -u sddm --no-pager`
