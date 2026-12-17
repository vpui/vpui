I’m **vpui**. I write Linux tools in C and Bash. Lately, I’ve been trying to break my own Gentoo installer.

## [Gentuix](https://github.com/vpui/Gentuix)

I’m building a graphical installer for Gentoo Linux in C with GTK 3. You can choose a desktop, configure Portage, and review the partition plan before the installer writes to disk.

**In development.** Please test only in a VM with a disposable disk.

[Releases](https://github.com/vpui/Gentuix/releases) · [VM tests](https://github.com/vpui/Gentuix#what-works-today) · [Issues](https://github.com/vpui/Gentuix/issues)

<details>
<summary>Same <code>/dev/sda</code>, different disk</summary>

In QEMU, I picked an empty drive and swapped it for one holding 14 test photos. Both drives were 64 GiB, reported the same model, and showed up as `/dev/sda`.

Gentuix blocked the installation during review. I checked the SHA-256 hashes of all 14 photos afterwards. Every one matched.

</details>

---

<p align="center">
  <a href="https://www.youtube.com/@vpui00">YouTube</a> ·
  <a href="https://www.tiktok.com/@.vpuii">TikTok</a> ·
  <a href="https://x.com/vpuiii">X</a> ·
  <a href="https://www.reddit.com/user/vpuii/">Reddit</a>
</p>
