# Archmox Installer ISO

**The bootable installer for the Archmox virtualization stack** — Proxmox VE
tooling ported to run natively on Arch Linux. Sponsored by the
[AcreetionOS Project](https://github.com/AcreetionOS-Code).

This image began life as the AcreetionOS Proxmox variant; it has become the
official Archmox installer. It is an auto-installing, Arch-based server ISO:
boot it, wait ~10 minutes, reboot into a fully configured system ready to
take the [archmox package stack](https://github.com/archmox/archmox)
(`pacman -Sy archmox-proxmox-ve`).

## What it does

| Stage | Behavior |
|-------|----------|
| Boot | Live environment, root autologin on tty1, install starts automatically |
| Install | Wipes first disk (virtio-preferred), installs base server, 10s abort window |
| Reboot | Credentials printed on console + saved to `/root/.credentials.txt` |
| First boot | Wizard asks: keep Cinnamon Desktop Experience, or strip to TTY-only |

VM-tuned out of the box: `qemu-guest-agent` enabled at install time,
serial console (`ttyS0`) on live media and installed GRUB, no wireless or
audio stacks (restore audio via `acreetionos-install-gui` if you keep the GUI).

Maintenance tooling ships included: `acreetionos-maintain`, the server
toolbox, setup wizards, and the six-user IAM model inherited from
AcreetionOS Server.

## Build

```bash
./build.sh
```

Output ISO lands in `../ISO/`. CI builds quarterly and on demand via
workflow_dispatch.

For the full source-stack build (PKGBUILDs, binary repo), see the
[archmox monorepo](https://github.com/archmox/archmox) and its
`scripts/release/make-iso.sh`.

## License

GPL-3.0 — see [LICENSE](LICENSE).

#KeepLinuxFree #AcreetionOSWillAlwaysBeFree
