![vpui](./vpui.png)

<p align="center">
  <a href="https://www.youtube.com/@vpui00"><img width="71" src="https://img.shields.io/badge/@vpui00-1b1b1b?style=flat-square&logo=youtube&logoColor=white" alt="YouTube"></a>
  <a href="https://www.tiktok.com/@.vpuii"><img width="64" src="https://img.shields.io/badge/@.vpuii-1b1b1b?style=flat-square&logo=tiktok&logoColor=white" alt="TikTok"></a>
  <a href="https://x.com/vpuiii"><img width="64" src="https://img.shields.io/badge/@vpuiii-1b1b1b?style=flat-square&logo=x&logoColor=white" alt="X"></a>
  <a href="https://www.reddit.com/user/vpuii/"><img width="62" src="https://img.shields.io/badge/u%2Fvpuii-1b1b1b?style=flat-square&logo=reddit&logoColor=white" alt="Reddit"></a>
</p>

## About me

I’m **vpui**. I build Linux tools in C and Bash. I’m interested in low-level programming, networking, and everything that happens between power-on and the first login prompt.

<p>
  <img width="43" src="https://img.shields.io/badge/C-1b1b1b?style=for-the-badge&logo=c&logoColor=F4F3EE" alt="C">
  <img width="65" src="https://img.shields.io/badge/Bash-1b1b1b?style=for-the-badge&logo=gnubash&logoColor=F4F3EE" alt="Bash">
  <img width="71" src="https://img.shields.io/badge/Linux-1b1b1b?style=for-the-badge&logo=linux&logoColor=F4F3EE" alt="Linux">
  <img width="81" src="https://img.shields.io/badge/Gentoo-1b1b1b?style=for-the-badge&logo=gentoo&logoColor=F4F3EE" alt="Gentoo">
</p>

## Gentuix &nbsp; ![In development](https://img.shields.io/badge/In_development-333333?style=flat-square)

I wanted to keep Gentoo’s flexibility without typing the same commands every time I set up a VM.

So I’m building **Gentuix**, a graphical installer for Gentoo Linux written in C with GTK 3. You can pick a desktop, configure Portage, and review the disk layout before installation. Save your choices as a JSON file and you can reuse them on the next install.

For now, please test Gentuix only in a VM with a disposable disk.

[![Source](https://img.shields.io/badge/Source-FAFAFA?style=for-the-badge&logo=github&logoColor=0A0A0A)](https://github.com/vpui/Gentuix)
[![Releases](https://img.shields.io/badge/Releases-232323?style=for-the-badge)](https://github.com/vpui/Gentuix/releases)
[![Issues](https://img.shields.io/badge/Issues-232323?style=for-the-badge)](https://github.com/vpui/Gentuix/issues)

## Test notes

<details>
<summary><b>What if I swap the drives?</b></summary>

In QEMU, I selected an empty 64 GiB drive and swapped it for one holding 14 test photos. Both drives reported the same model and appeared as `/dev/sda`.

Gentuix caught the change during review and blocked the installation. I checked the SHA-256 hashes afterwards. All 14 photos were unchanged.

</details>

<details>
<summary><b>A GUI on Gentoo Minimal?</b></summary>

Yes. In a diskless VirtualBox VM, Gentuix downloaded about 114 MiB from Gentoo mirrors and started the graphical wizard with just the Minimal ISO attached. This test covered startup only.

[How it works (in Polish)](https://github.com/vpui/Gentuix/blob/main/docs/minimal-compact.md)

</details>

<details>
<summary><b>Will it boot without the ISO?</b></summary>

I installed Gentoo from LiveGUI in an amd64 VirtualBox VM with UEFI, systemd, and ext4. After I ejected the ISO and rebooted, I logged into Hyprland through SDDM.

[View the tested configuration](https://github.com/vpui/Gentuix#what-works-today)

</details>

## GitHub activity

![GitHub contributions](https://github-readme-activity-graph.ashutosh-dwivedi0710.workers.dev/graph?username=vpui&bg_color=060606&color=c8c8c8&line=ffffff&point=ffffff&area=true&area_color=aaaaaa&hide_border=true&hide_title=true&height=240&radius=0)
