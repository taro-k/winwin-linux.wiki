WinWin Linuxは、ポスト・スノーデン氏時代において, 特にインストール済みの<br>
Windowsのための安全なラッパー（包み紙）OSとなることを目指しています。簡単に<br>
起動できるWinWin Linux上で、すでにインストールされているWindowsが<br>
そのまま動作します。インストール済みのWindowsに悪影響を与えることなく、<br>
USBメモリかCD-Rから簡単に起動できます。これでWinWin Linuxを<br>
あなたのPCにインストールする前に、動作するかテストをすることができます。<br>
WinWinLinuxは最新のDebian安定版に基づいています。

![winwin-diagram](http://36.55.236.101/winwinlinux/winwin-diagram2.png)

## ダウンロード
WinWin Linuxのダウンロードやご利用は無料です。<br>
バージョン 1.0 Windows XP (32bit) パソコン用.

*   ISOイメージ (625MB):<br>
    [http://wiwinlinux.org/download/iso/winwinlinux-1.0-XP32bit.iso](http://winwinlinux.org/download/iso/winwinlinux-1.0-XP32bit.iso)<br>
    md5sum: 82196e5d397d77c0b8940f44e23c17a8
*   ISOイメージ　bitTorrent:
*   ソースコード: [https://github.com/taro-k/winwin-linux/](https://github.com/taro-k/winwin-linux/)

### 過去のバージョン
バージョン 0.2 はテストステップのみ提供しています。<br>
バージョン 0.2 (テスト版) Windows XP (32bit) パソコン用.
*   ISOイメージ (529MB):<br>
    [http://wiwinlinux.org/download/iso/winwinlinux-0.2-XP32bit.iso](http://36.55.236.101/winwinlinux/iso/winwinlinux-0.2-XP32bit.iso)<br>
    md5sum: 4b258ad9e6103481e192f55579b0feac

## 使い方
主に３つのステップ:

1. テスト: USBメモリかCDまたはDVDで起動するだけで、動作確認ができます。
2. インストール: ローカルのハードディスクにシステムをインストールします。
3. 改善: パフォーマンス（動作速度など）を改善するためできることがたくさんあります。

### ステップ 1. テスト
USBメモリかCDまたはDVDで起動するだけで、動作確認ができます。このテストのために<br>
インストールは不要。心配しないで、このテストはインストール済みのWindowsに悪影響を<br>
及ぼしません。なぜなら読込専用で処理が進められるからです。

1. ISOイメージをダウンロードしてください。もしあなたがbitTorrentを使えるなら助かります。
2. ISOイメージをUSBメモリかCDまたはDVDに焼いてください。起動するデバイスを選ぶために<br>
BIOSの設定を変える必要があるかもしれません。この点について全く理解ができなければ<br>
あなたのまわりのパソコンに少し詳しい人に聞いてください。<br>
[コツ] もし可能であれば、USBメモリを使う方が動作が速いかもしれません。
3. もし起動に成功したら、以下のようなメニューが表示されるでしょう。<br>
"WinWinLinux 1.0 (686-PAE)"<br>
[注意] WinWin Linuxの動作はこの時点では**大変遅い**に違いありません。<br>
しかしこれはステップ2やステップ3で改善されます。
4. 起動したあと、デスクトップの"winwin-vbox"をダブルクリックしてください。<br>
**[警告]** WinWin Linuxはこの時点では読込専用で動作しています。つまり保存した<br>
ファイルや変更は、次の起動のには保存されていません。<br>
[コツ] もしLinuxに詳しいなら、事前にターミナルを開いて以下を実行して下さい。<br>
`$ sudo apt-get update && sudo apt-get install winwin-tools`
5. "winwin-vbox"はPC内のインストール済みWindowsを自動で探して、<br>
その起動に必要な準備をします。準備ができたらソフトVirtualboxが自動で立ち上がります。<br>
サイドメニューに例えば"sda"や"hda"のような項目があるでしょう。
6. ここで"start"を選択してWindowsを起動する前に, いくつかの設定変更が<br>
良いかもしれません。"Setting"ボタンをクリックして下さい。
    * もしノートパソコンのタッチパッドを使っているなら、以下のように変更してください。<br>
    System -> Pointing Device -> USB Tablet or USB multi touch.
7. もし"start"ボタンをクリックした後、Windowsは起動しましたか？おめでとう！<br>
WinWin Linuxはあなたのパソコンで動作します。<br>
(Windowsは自動的にいくつかのドライバをインストールして、再起動をしようとするでしょう。)<br>
**[警告]** 現時点では、WinWin Linux上のWindowsも、読込専用(Immutable)で<br>
動作をしています。これは、Windowsへの変更も保存されていないことを意味します。<br>
とても気をつけて下さい。例えば、E-mailをチェックした場合、メールソフトはメールサーバから<br>
多くの場合そのメールを削除します。しかしそのメールはどこにも保存されていません！！
8. もしWindowsが、起動の途中でストップしたり、エラーが示された真っ青な画面を<br>
表示しながら再起動を繰り返す場合は以下をお試し下さい。
    * 他の設定: System -> Enable I/O APIC -> offにする。または
    * もしあなたのパソコンがデュアルコアCPUなら<br>
      system -> Processor -> Processor(s) -> 2CPUs<br>
      (もしあなたのパソコンで、成功する設定を見つけたなら、それを我々に<br>
      教えていただけるととても助かります。)
    * または、もう一つの選択肢"Qemu"を用意しています。
9. "Qemu"を試してください。<br>
デスクトップの"winwin-qemu"をダブルクリックします。すると別の新しいアイコンが<br>
デスクトップにできるでしょう。それでQemuを試すことができます。

### ステップ 2. インストール
(ただいま書きかけ中です。Stay tuned.)<br>

### ステップ 3. 改善

もし何か問題が発生したら我々に知らせてください。

## リリース計画 (改訂されることがあります)
### April 3, 2014: バージョン 0.2 (テスト版) リリース。<br>
**Windows XP (32bit)のみが対象です。** これはWinWin Linuxの基本的な<br>
考えを示すテスト版です。現時点ではWindows XP (32bit)のみに焦点をあてています。<br>
WinWin Linuxがあなたのパソコンで使えるかどうか、確認することができます。<br>
ファイアウォール機能やインストール機能はまだ含んでいません。<br>
開発者やユーザの方の貢献を非常に歓迎します。<br>
(どのように貢献するか、については下記を見てください。)

### April 9, 2014: バージョン 1.0 リリース。<br>
**Windows XP (32bit)のみが対象です。** 新しい機能は以下の通りです。
* インストール機能<br>
* 自動セキュリティ更新機能

### どこかの日, 2014: バージョン 1.? がリリースされるでしょう。
* ファイアウォール機能 Windows用(WinWin Linux上での動作時)<br>
Windows XP (32bitと64bit)が対象。

### April 8, 2015: バージョン 2.0
Windows VistaとXP (32bitと64bit)

### April 8, 2016: バージョン 3.0
Windows 7とVistaとXP (32bitと64bit)

## どのように貢献するか
### ユーザの場合
* テストの結果や不具合を報告して下さい。
* 文書を書くのを手伝って下さい。
* ISOイメージをbitTorrentでホストしてください。

### 開発者・プログラマの場合
* 開発に参加してください！取り組む仕事がたくさんあるに違いない。
* テストの結果や不具合を報告して下さい。
* 文書を書くのを手伝って下さい。
* ISOイメージをbitTorrentでホストしてください。

## 寄付してくれる？
現在、ISOイメージは貧弱なサーバで配布されています。あなたの寄付は非常に<br>
歓迎です、それはより良いサーバのために使われるでしょう。

* Bitcoin

## 保証など
WinWin Linuxのご利用に際してはいかなる保証もございません。

## 謝辞
WinWin LinuxはDebianプロジェクト、Debian liveプロジェクトそして<br>
もちろん多くのGNUソフトウェア・"フリー"ソフトウェアの上に成り立っています。

         1         2         3         4         5         6         7         8