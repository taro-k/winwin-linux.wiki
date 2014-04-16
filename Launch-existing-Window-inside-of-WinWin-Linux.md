This document discusses about how to launch existing Windows inside<br>
of WinWin Linux.

## Test launch (read-only mode)
### Virtualbox
1. Double click desktop icon "winwin-vbox".<br>
**[WARNING]** WinWin Linux is running as read-only mode, which means any<br>
files or any changes are **NOT** stored for next boot.<br>
[Tips] In advance, if you are familiar with Linux, open terminal and run<br>
`$ sudo apt-get update && sudo apt-get install winwin-tools`
2. "winwin-vbox" tries to detect existing Windows system in your PC and<br>
prepare to boot it. When it finishes, a software Virtualbox automatically<br>
started and you see an entry like "sda" or "hda" on side memu.
3. Before you "start" to boot Windows, some modifications will help you.<br>
Click "Setting" botton.
    * If you use touch pad of laptop, change setting at<br>
    System -> Pointing Device -> USB Tablet or USB multi touch.
4. If you see Windows booted after you "start", congratulations!<br>
WinWin Linux works for you.<br>
(Windows must automatically install some drivers and ask you for reboot.)<br>
**[WARNING]** The inside Windows also run as "read-only" mode (Immutable),<br>
which means any files or any changes are NOT stored, please be very careful.<br>
For exapmle: if you check e-mail with mail software, which delete e-mail<br>
from mail server after downloading. But such e-mail are **NOT** stored!!
5. If Windows doesn't boot like stop booting or repeat reboots with bule<br>
screen error, try followings.
    * Try other settings: System -> Enable I/O APIC -> off, or
    * System -> Processor -> Processor(s) -> 2CPUs if you run Dual-core PC.<br>
      (If you find suitable setting for you, reporting us will be very helpful.)
    * Or we have other choice, "Qemu" described in next sub-section.

### Qemu
Double click "winwin-qemu" on desktop, then, new icon will be created at<br>
desktop, which is to launch another emulator, "Qemu".

## Launch in "write-through" mode
After you tested launching existing Windows in read-only mode, you will<br>
move to "write-through" mode, in which all changes are recorded.

### VirtualBox
Menu: File -> Virtual Media Manager<br>
in Hard drive tab, find *.vmdk like sda1.vmdk<br>
show detail, then you find like {aed9a0f4-xxxx-xxxx...}, whose Type is<br>
"differencing". Choose "Release" in above icon.<br>
"Remove" this differencing.<br>
Choose "Delete" in "VirtualBox - Question" to ask delete this storage file.<br>
"Modify" *.vmdk like sda1.vmdk<br>
Choose mod: "Immutable" -> "Writethrough", then "OK".<br>
Choose "Setting" -> "Storage", choose "Controller: IDE" and "Add Hard Disk"<br>
"Choose existing disk", choose directory "winwin-vm", choose ?da1.vmdk<br>
like sda1.vmdk, then "Open". Then "OK" and "Start".

### Qemu
