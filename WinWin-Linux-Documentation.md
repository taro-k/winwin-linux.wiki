In a post-Sir. Snowden age, WinWin Linux aims to be an OS as safe wrapper<br>
especially for Windows pre-installed in your PC.<br>
Easy boot WinWin Linux let your existing Windows run inside of it. Just boot<br>
by USB memory or CD-R without side effects for existing Windows to test<br>
whether WinWin Linux can work on your PC before the installation.<br>
WinWinLinux is based on the latest stable release of Debian GNU/Linux.

![winwin-diagram](http://winwinlinux.org/download/winwin-diagram2.png)

## Download
You can download and use for free.<br>
Please visit [download page](https://github.com/taro-k/winwin-linux/wiki/Download).

## How to use
Three major steps:

1. Test: Just boot by USB memory or CD/DVD to test if it works for you.<br>
2. Install: Function to install to local hard disk.
3. Improve: Many tips to get much better performance.

### Step 1. Test
Just boot by USB memory or CD-R to test if it works for you. No installation<br>
is needed. Don't worry, no side effects for existing Windows is expected<br>
because the process is set to read-only mode.

1. Download ISO image. If you can use bitTorrent, it is great help for us.
2. Burn ISO image to USB memory or CD/DVD. You may need to change BIOS<br>
setting to choose boot device. If you have no idea about this point,<br>
ask IT-guy around you!<br>
[TIPS] USB memory may work faster if your PC can boot from.
3. After you booted successfully, choose boot menu like<br>
"WinWinLinux 1.0 (686-PAE)"<br>
[Note] WinWin Linux must work **very slow** at this step, but it will be<br>
improved by step 2 and 3.
4. After booting, double click desktop icon "winwin-vbox".<br>
**[WARNING]** WinWin Linux is running as read-only mode, which means any<br>
files or any changes are **NOT** stored for next boot.<br>
[Tips] In advance, if you are familiar with Linux, open terminal and run<br>
`$ sudo apt-get update && sudo apt-get install winwin-tools`
5. "winwin-vbox" tries to detect existing Windows system in your PC and<br>
prepare to boot it. When it finishes, a software Virtualbox automatically<br>
started and you see an entry like "sda" or "hda" on side memu.
6. Before you "start" to boot Windows, some modifications will help you.<br>
Click "Setting" botton.
    * If you use touch pad of laptop, change setting at<br>
    System -> Pointing Device -> USB Tablet or USB multi touch.
7. If you see Windows booted after you "start", congratulations!<br>
WinWin Linux works for you.<br>
(Windows must automatically install some drivers and ask you for reboot.)<br>
**[WARNING]** The inside Windows also run as "read-only" mode (Immutable),<br>
which means any files or any changes are NOT stored, please be very careful.<br>
For exapmle: if you check e-mail with mail software, which delete e-mail<br>
from mail server after downloading. But such e-mail are **NOT** stored!!
8. If Windows doesn't boot like stop booting or repeat reboots with bule<br>
screen error, try followings.
    * Try other settings: System -> Enable I/O APIC -> off, or
    * System -> Processor -> Processor(s) -> 2CPUs if you run Dual-core PC.<br>
      (If you find suitable setting for you, reporting us will be very helpful.)
    * Or we have other choice, "Qemu".
9. Try "Qemu"<br>
Double click "winwin-qemu" on desktop, then, new icon will be created at<br>
desktop, which is to launch another emulator, "Qemu".

### Step 2. Install
After you confirmed WinWin Linux can work on you PC, let's install<br>
WinWin Linux to local hard disk.<br>

You need to prepare disk space for WinWin Linux (approx. 10GB).<br>
If you already have some disk space, skip here, however,<br>
in most cases, pre-installed Windows fully uses your entire disk.<br>

#### Slim up Windows
Launch Windows natively and a some tips to make free space are
* Delete unused applications
* Delete data that you don't need
then,
* Temporarily, turn off hibernation and paging file, and do deflag.<br>
Proprietary deflag software may help you to make much free space.

#### Backup up Windows
You may backup whole of Windows area or important data before proceed,<br>
especially if you are new to Linux.

#### Shrink Windows
Boot WinWin Linux from USB/CD-R, then you can see "GParted" in<br>
menu -> System.<br>
Launch GParted and shrink Windows area.

***

Then, reboot and choose "Install" or "Graphical Install".<br>
Installation is basically same as debian, so you can refer<br>
[Debian GNU/Linux Installation Guide](https://www.debian.org/releases/stable/amd64/index.html.en)
in detail. The main difference is "package selection".<br>
You don't need to choose packages because WinWin Linux packages are<br>
automatically chosen.<br>
In partitioning, you should choose "manual".<br>
Please note that the name of system will always be "Debian", not<br>
"WinWin Linux" in whole installation process, because we don't work on it<br>
yet although it must be one of the most excited task for developer!

After installation, you have to add your user to group sudo, disk<br>
and vboxusers. At first time boot, login as "root", then launch terminal<br>
and execute,<br>
`# gpasswd -a YOUR_USER_NAME sudo disk vboxusers`<br>
Of course substitute YOUR_USER_NAME by the name of your user.<br>
You have to do this every time when you allow new user to launch Windows.

[known problem]
If you use Qemu after installation, it will first show grub menu<br>
in some second. Please choose Windows, not Linux to launch!<br>
We will try to fix this problem.

### Step 3. Improve

(I am writing just now!! Stay tuned.)<br>

If you have any problem, please report to us.

## Release plan (to be revised)
### April 3, 2014: Version 0.2 (testing) is released.<br>
**Only for Windows XP (32bit).** This is testing version to show basic<br>
concept of WinWin Linux. It focuses only Windows XP (32bit) at this moment.<br>
You can check if WinWin Linux can work on your PC. At this version,<br>
no firewall for inside Windows nor Installation function are provided.<br>
Developers and users are very welcomed to contribute!<br>
(See blow to find out how you can contribute.)

### April 9, 2014: Version 1.0 is released.
**Only for Windows XP (32bit)**. New important functions are
* Installation function.<br>
* Automatic security update.

### Some day, 2014: Some Version 1.x wil be released.<br>
For Windows XP (32bit and 64bit). New important functions will be
* Firewall function for inside Windows.

### April 8, 2015: Version 2.0
For Windows Vista and XP (32bit and 64bit)

### April 8, 2016: Version 3.0
For Windows 7, Vista and XP (32bit and 64bit)

## How you can contribute
### Dear users
* Report your results or bugs.
* Documentation!
* Host ISO image by bitTorrent.

### Dear developers/programmers
* Report your results or bugs.
* Join coding! We must have a lot of things to conquer.
* Documentation!
* Host ISO image by bitTorrent.

## Donation?
At this moment, we use a poor server to distribute ISO image.<br>
Your donation is very welcome, which we will use for better server.

* Bitcoin

## Warranty
WinWinLinux comes with ABSOLUTELY NO WARRANTY.

## Acknowledgement
WinWin Linux is greatly owed to Debian, Debian Live project,<br>
and, of couse, many GNU/free softwares.<br>
Also thanks to
* Mr. Tran Phu Son for test netbook and other helps
* Mr. Trung and Mr. Niwa for test laptop
* Ms. Kanae for test laptop

         1         2         3         4         5         6         7         8