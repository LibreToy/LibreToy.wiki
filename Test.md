## tested distributions/images

| Distibution   | Image | `fat32` | `vfat` | `exfat` | `ext2` | `ext3` | `ext4` | `zfs` | Notes |
| ------------- | ----- | ------- | ------ | ------- | ------ | ------ | ------ | ----- | ----- |
| NixOS         | [latest-nixos-minimal-x86_64-linux.iso](https://channels.nixos.org/nixos-25.11/latest-nixos-minimal-x86_64-linux.iso) | | | ❌ | ✅ | | ✅ | |  |
| Debian        | [debian-live-13.1.0-amd64-mate.iso](https://cdimage.debian.org/debian-cd/current-live/amd64/iso-hybrid/debian-live-13.1.0-amd64-mate.iso) | | | | ✅ | | ✅ | |  |
| Zorin         | [Zorin-OS-18-Education-64-bit-r3.iso](https://mirror.23m.com/zorinos/isos/18/Zorin-OS-18-Education-64-bit-r3.iso) | | | | ✅ | | | |  |
| Windows 10    | [Win10_22H2_EnglishInternational_x64v1.iso](https://www.microsoft.com/de-de/software-download/windows10ISO) | | | ❌ | ❌ | | | |  |
| Rocky 10      | [Rocky-10.1-x86_64-dvd1.iso](https://download.rockylinux.org/pub/rocky/10/isos/x86_64/Rocky-10.1-x86_64-dvd1.iso) | | | | (✅) | | | | <pre>menuentry "Rocky" {<br/> insmod part_gpt<br/> insmod ext2<br/> insmod loopback<br/> set isofile="/iso/Rocky-10.1-x86_64-dvd1.iso"<br/> loopback loop (hd0,gpt5)$isofile<br/> linux (loop,gpt1)/images/pxeboot/vmlinuz noeject inst.stage2=hd:/dev/sdb5:$isofile<br/> initrd (loop,gpt1)/images/pxeboot/initrd.img<br/>}</pre> |
|               | []() | | | | | | | |  |
