         1         2         3         4         5         6         7         8<br>
In a post-Sir. Snowden age, WinWin Linux aims to be an OS as safe wrapper<br>
especially for Windows already installed in your PC.<br>
Easy boot WinWin Linux let your existing Windows run inside of it. Just boot by <br>
USB memory or CD-R without side effects for existing Windows to test if WinWin <br>
Linux can work on your PC before the installation.

## Download
Version 0.2 (testing) for Windows XP (32bit) installed PC.

*   ISO image (529MB):<br>
    [http://36.55.236.101/wiwinlinux/iso/winwinlinux-0.2-XP32bit.iso](http://36.55.236.101/winwinlinux/iso/winwinlinux-0.2-XP32bit.iso)<br>
    md5sum: 4b258ad9e6103481e192f55579b0feac
*   ISO image at bitTorrent:
*   Source code: [https://github.com/taro-k/winwin-linux/](https://github.com/taro-k/winwin-linux/)

## How to use
Three major steps:

1. Test: Just boot by USB memory or CD/DVD to test if it works for you. (Version 0.2 provide only this step.)
2. Install: Version 1.0 will provide installation function.
3. Improve: Many tips to get much better performance.

### Step 1. Test
Just boot by USB memory or CD-R to test if it works for you. No installation is needed.
Don't worry, no side effects for existing Windows is expected because the process is set to read-only mode.<br>
1. Download ISO image. If you can use bitTorrent, it is great help for us.<br>
2. Burn ISO image to USB memory or CD/DVD. You may need to change BIOS setting to choose boot device. If you have no idea about this point, ask IT-guy around you!<br>
[TIPS] If your PC can boot from USB memory, it may work faster than CD/DVD booting.<br>
3. After you booted successfully, choose boot menu like "WinWinLinux 0.2 testing (686-PAE)"<br>
[Note] WinWin Linux must work **very slow** at this step. It will be improved by step 2 and 3.<br>
4. After launching graphical desktop, double click desktop icon "winwin-vbox".<br>
**[WARNING]** WinWin Linux is running as read-only mode, which means any files or any changes are **NOT** stored for next boot.<br>
[Tips] If you are familiar with Linux, the following may make you better before above.<br>
Open terminal and run<br>
`$ sudo apt-get update && sudo apt-get install winwin-tools`<br>
5. "winwin-vbox" tries to detect existing Windows system in your PC and prepare to boot it. When it finishes, a software Virtualbox automatically started and you see an entry like "sda" or "hda" on side memu.<br>
6. Before you "start" to boot Windows, some modifications will help you. Click "Setting" botton. <br>
If you use touch pad of laptop, change setting at System -> Pointing Device -> USB Tablet or USB multi touch.<br>
7. If you see Windows booted after you "start", congratulations! WinWin Linux can work for you. (Windows will automatically install some drivers and ask you for reboot.) Please wait version 1.0, which let you make installation.<br>
**[WARNING]** The inside Windows also run as "read-only" mode (Immutable), which means any files or any changes are NOT stored, please be very careful. For exapmle: if you check e-mail with mail software, which delete e-mail from mail server after downloading. But such e-mail are **NOT** stored!! <br>
8. If Windows doesn't boot like stop booting or repeat reboots with bule screen error, try followings.
    * Try other settings: System -> Enable I/O APIC -> off, or
    * System -> Processor -> Processor(s) -> 2CPUs if you run Dual-core PC.
      If you find suitable setting for your PC, reporting us will be very helpful.
    * Or we have other choice, "Qemu".
9. Try "Qemu"<br>
Double click "winwin-qemu" on desktop, then, new icon will be created at desktop, which is to launch another emulator, "Qemu".

(I am writing just now!! Stay tuned.)
If you have any problem, please report to us.<br>

1. shelf.mxp ... マトリックスなんとかのプロジェクトファイル。バイナリ。
2. shelf.webgl/ ... 上のプロジェクトから作成したHTML5用のランタイムファイルを生成するディレクトリ。
    * assets/ ... bootstrap用のディレクトリ。
    * images/ ... 画像を置くディレクトリ。
    * js/ ... JavaScript用のディレクトリ。
        * matrixengine-controller-skeleton.js  ... MVCでいうCの部分だが、自動生成されたファイルなので使わない。
        * controller.js ... 上を書き換えて使えるようにしたファイル。どこを書き換えたかは後述。
        * model.js ... MVCのMの部分。ほとんどの変更はこのファイル。Modelクラスを定義している。
        * その他の.js ... プロジェクトが自動生成したファイルなので、ランタイムを作るたびに上書きされるので弄らない。
    * index.html　... メインのHTMLファイル。
    * sample.html ... プロジェクトが自動生成したゴミ。基本的には使わない。
    * manual.html ... 取り扱い説明書。
    * deploy ... デプロイ用のシェルスクリプト。
3. misc/ ... テスクチャに使えそうな画像を適当に置くディレクトリ。
4. bag_images/ ... バックの商品画像置き場。
5. bag\_info/ ... バックの情報用のCSVなどを置くディレクトリ。
    * bags.csv ...バックの情報用のCSV
    * csv_to_array.rb ... CSVを入力として JavaScript の Array 風に変換して出力するスクリプト。
    * array.js ... 上のファイルの成果物。

* hls_spot/ ... 画像の色相を計算するためのXcodeのプロジェクト。openCVを利用。
* preview.rb ... WEBrick を利用して localhost:3000 でプレビューするためのスクリプト。

### Step 2. Install

### Step 3. Improve

## Release plan (to be revised)
### April 3, 2014: Version 0.2 (testing) is released.<br>
**Only for Windows XP (32bit).** This is testing version to show basic concept of WinWin Linux.
It focuses only Windows XP (32bit) at this moment.
You can check if WinWin Linux can work on your PC.
At this version, no firewall for inside Windows nor Installation function are provided.
Developers and users are very welcomed to contribute! See blow to find out how you can contribute.

### April 8, 2014: Version 1.0 will be released.<br>
**Only for Windows XP (32bit)**. New important functions will be
* Firewall function for inside Windows.<br>
* Installation function.<br>
* Automatic security update.

### Some day, 2014: Some Version 1.x wil be released.
For Windows XP (32bit and 64bit)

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
At this moment, we use a poor server to distribute ISO image. Your donation is very welcome, which we will use for better server.
* Bitcoin

## Acknowledgement
WinWin Linux is greatly owed to Debian, Debian Live project,
and, of couse, many GNU/free softwares.


