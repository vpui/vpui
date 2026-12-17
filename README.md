# ![vpui](./vpui.png)

[![YouTube @vpui00][yt-icon]][youtube]
[![TikTok @.vpuii][tt-icon]][tiktok]
[![X @vpuiii][x-icon]][x]
[![Reddit u/vpuii][rd-icon]][reddit]

## About me

I’m **vpui**. I build Linux tools in C and Bash. I’m interested in low-level
programming, networking, and everything that happens between power-on and
the first login prompt.

![C][c] ![Bash][bash] ![Linux][linux] ![Gentoo][gentoo]

## Gentuix ![In development][status]

I’m building **[Gentuix][repo]**, a graphical installer for Gentoo Linux
written in C with GTK 3. I wanted to choose what goes into each system
without typing the same commands every time I set up a new VM.

You can pick a desktop, configure Portage, and review the disk layout
before installation. You can also save your settings as a JSON file
and reuse them on the next install.

**Testing Gentuix?** Please use a VM with a disposable virtual disk.

[![Source code][code-icon]][repo]
[![Releases][releases-icon]][releases]
[![Issues][issues-icon]][issues]

## Test notes

- **Disk swap.** In QEMU, I replaced an empty 64 GiB drive with one of
  the same size containing 14 test photos. The device name stayed the same
  (`/dev/sda`), but Gentuix detected the swap and blocked the installation.
  All 14 photos had matching SHA-256 hashes before and after the test.
- **[Gentoo Minimal][minimal].** The graphical installer opened in a
  diskless VM after downloading about 114 MiB. This test covered startup only.
- **[First boot][boot].** After installing Gentoo from LiveGUI in VirtualBox,
  I removed the ISO, rebooted the VM, and logged into Hyprland through SDDM.

## GitHub activity

![GitHub contributions over the past month][activity]

[youtube]: https://www.youtube.com/@vpui00
[tiktok]: https://www.tiktok.com/@.vpuii
[x]: https://x.com/vpuiii
[reddit]: https://www.reddit.com/user/vpuii/
[repo]: https://github.com/vpui/Gentuix
[releases]: https://github.com/vpui/Gentuix/releases
[issues]: https://github.com/vpui/Gentuix/issues
[minimal]: https://github.com/vpui/Gentuix/blob/main/docs/minimal-compact.md
[boot]: https://github.com/vpui/Gentuix#what-works-today

[yt-icon]: https://img.shields.io/badge/vpui00-1b1b1b?style=flat-square&logo=youtube&logoColor=white
[tt-icon]: https://img.shields.io/badge/.vpuii-1b1b1b?style=flat-square&logo=tiktok&logoColor=white
[x-icon]: https://img.shields.io/badge/vpuiii-1b1b1b?style=flat-square&logo=x&logoColor=white
[rd-icon]: https://img.shields.io/badge/vpuii-1b1b1b?style=flat-square&logo=reddit&logoColor=white
[c]: https://img.shields.io/badge/C-1b1b1b?style=flat-square&logo=c&logoColor=white
[bash]: https://img.shields.io/badge/Bash-1b1b1b?style=flat-square&logo=gnubash&logoColor=white
[linux]: https://img.shields.io/badge/Linux-1b1b1b?style=flat-square&logo=linux&logoColor=white
[gentoo]: https://img.shields.io/badge/Gentoo-1b1b1b?style=flat-square&logo=gentoo&logoColor=white
[status]: https://img.shields.io/badge/In_development-333333?style=flat-square
[code-icon]: https://img.shields.io/badge/Source-FAFAFA?style=for-the-badge&logo=github&logoColor=0A0A0A
[releases-icon]: https://img.shields.io/badge/Releases-232323?style=for-the-badge
[issues-icon]: https://img.shields.io/badge/Issues-232323?style=for-the-badge
[activity]: https://github-readme-activity-graph.ashutosh-dwivedi0710.workers.dev/graph?username=vpui&bg_color=060606&color=c8c8c8&line=ffffff&point=ffffff&area=true&area_color=aaaaaa&hide_border=true&hide_title=true&height=240&radius=0
