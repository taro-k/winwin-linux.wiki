WinWin Linuxは、ポスト・スノーデン氏時代において, 特にインストール済みのWindowsのための<br>
安全なラッパー（包み紙）OSとなることを目指しています。簡単に起動できるWinWin Linux上で、<br>
すでにインストールされているWindowsがそのまま動作します。インストール済みのWindowsに<br>
悪影響を与えることなく、USBメモリかCD-Rから簡単に起動できます。これでWinWin Linuxを<br>
あなたのPCにインストールする前に、動作するかテストをすることができます。

![winwin-diagram](http://36.55.236.101/winwinlinux/winwin-diagram2.png)

## ダウンロード
バージョン 0.2 (テスト版) Windows XP (32bit) パソコン用.

*   ISOイメージ (529MB):<br>
    [http://36.55.236.101/wiwinlinux/iso/winwinlinux-0.2-XP32bit.iso](http://36.55.236.101/winwinlinux/iso/winwinlinux-0.2-XP32bit.iso)<br>
    md5sum: 4b258ad9e6103481e192f55579b0feac
*   ISOイメージ　bitTorrent:
*   ソースコード: [https://github.com/taro-k/winwin-linux/](https://github.com/taro-k/winwin-linux/)

## 使い方
主に３つのステップ:

1. テスト: USBメモリかCDまたはDVDで起動するだけで、動作確認ができます。<br>
   (バージョン 0.2 はこのステップのみ提供しています。)
2. インストール: バージョン 1.0 でこの機能は提供予定です。
3. 改善: パフォーマンス（動作速度など）を改善するためできることがたくさんあります。

### ステップ 1. テスト
USBメモリかCDまたはDVDで起動するだけで、動作確認ができます。このテストのためにインストールは不要。<br>
心配しないで、このテストはインストール済みのWindowsに悪影響は及ぼしません。なぜなら読込専用で<br>
処理が進められるからです。

1. ISOイメージをダウンロードしてください。もしあなたがbitTorrentを使えるなら助かります。
2. ISOイメージをUSBメモリかCDまたはDVDに焼いてください。起動するデバイスを選ぶために<br>
BIOSの設定を変える必要があるかもしれません。この点について全く理解ができなければ<br>
あなたのまわりのパソコンに少し詳しい人に聞いてください。<br>
[コツ] もし可能であれば、USBメモリを使う方が動作が速いかもしれません。
3. もし起動に成功したら、以下のようなメニューが表示されるでしょう。<br>
"WinWinLinux 0.2 testing (686-PAE)"<br>
[注意] WinWin Linuxの動作はこの時点では**大変遅い**に違いありません。<br>
しかしこれはステップ2やステップ3で改善されます。
4. 起動したあと、デスクトップの"winwin-vbox"をダブルクリックしてください。<br>
**[警告]** WinWin Linuxはこの時点では読込専用で動作しています。つまり保存した<br>
ファイルや変更は、次の起動のには保存されていません。<br>
[コツ] もしLinuxに詳しいなら、事前にターミナルを開いて以下を実行して下さい。<br>
`$ sudo apt-get update && sudo apt-get install winwin-tools`
5. "winwin-vbox"はPC内のインストール済みWindowsを自動で探して、その起動に必要な<br>
準備をします。準備ができたらソフトVirtualboxが自動で立ち上がります。サイドメニューに<br>
例えば"sda"や"hda"のような項目があるでしょう。
6. ここで"start"を選択してWindowsを起動する前に, いくつかの設定変更が良いかもしれません。<br>
"Setting"ボタンをクリックして下さい。
    * もしノートパソコンのタッチパッドを使っているなら、以下のように変更してください。<br>
    System -> Pointing Device -> USB Tablet or USB multi touch.
7. もし"start"ボタンをクリックした後、Windowsは起動しましたか？おめでとう！<br>
WinWin Linuxはあなたのパソコンで動作します。<br>
(Windowsは自動的にいくつかのドライバをインストールして、再起動をしようとするでしょう。)<br>
バージョン 1.0をお待ち下さい。それであなたはWinWin Linuxをインストールできるようになります。<br>
**[警告]** 現時点では、WinWin Linux上のWindowsも、読込専用(Immutable)で<br>
動作をしています。これは、Windowsへの変更も保存されていないことを意味します。<br>
とても気をつけて下さい。例えば、E-mailをチェックした場合、メールソフトはメールサーバから<br>
多くの場合そのメールを削除します。しかしそのメールはどこにも保存されていません！！
8. もしWindowsが、起動の途中でストップしたり、エラーが示された真っ青な画面を表示しながら<br>
再起動を繰り返す場合は以下をお試し下さい。
    * Try other settings: System -> Enable I/O APIC -> off, or
    * System -> Processor -> Processor(s) -> 2CPUs if you run Dual-core PC.<br>
      (If you find suitable setting for you, reporting us will be very helpful.)
    * Or we have other choice, "Qemu".
9. Try "Qemu"<br>
Double click "winwin-qemu" on desktop, then, new icon will be created at<br>
desktop, which is to launch another emulator, "Qemu".

(I am writing just now!! Stay tuned.)<br>
If you have any problem, please report to us.

### Step 2. Install

### Step 3. Improve

## Release plan (to be revised)
### April 3, 2014: Version 0.2 (testing) is released.<br>
**Only for Windows XP (32bit).** This is testing version to show basic<br>
concept of WinWin Linux. It focuses only Windows XP (32bit) at this moment.<br>
You can check if WinWin Linux can work on your PC. At this version,<br>
no firewall for inside Windows nor Installation function are provided.<br>
Developers and users are very welcomed to contribute!<br>
(See blow to find out how you can contribute.)

### April 8, 2014: Version 1.0 will be released.
**Only for Windows XP (32bit)**. New important functions will be

* Firewall function for inside Windows.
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
At this moment, we use a poor server to distribute ISO image.<br>
Your donation is very welcome, which we will use for better server.

* Bitcoin

## Acknowledgement
WinWin Linux is greatly owed to Debian, Debian Live project,<br>
and, of couse, many GNU/free softwares.

         1         2         3         4         5         6         7         8