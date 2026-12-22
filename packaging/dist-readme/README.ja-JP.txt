OpenInputBridge インストールガイド　1.03 2026-12-22 Applet LLC
==============================================================

このパッケージは、Interception プロトコル互換のWindows用キーボード/マウス
入力インターセプトドライバ「OpenInputBridge」をインストールします。
本製品は評価版であり、デバイスドライバは、テスト署名版あるいは、EV署名版となります。

動作環境
--------
- Windows 11 25H2以上、またはWindows 10 (x64、バージョン1607以降)
- インストールのための管理者権限
- テスト署名モード
　テスト署名のデバイスドライバがロードできるよう設定された環境が必要です。
　すなわち、BitLocker/セキュアブート未使用 であり、かつ
　bcdedit /set TESTSIGNING ON設定後、再起動が必要です。 

インストール手順
----------------
1. 「setup.bat」を実行してください。
2. インストール完了には再起動が必要です。

【重要】展開先のフォルダについて
このzipは、展開した場所がそのままインストール先になります。インストール後にこの
フォルダを移動・削除しないでください。また、OneDriveなど同期対象になっているフォルダ
（同期対象の「デスクトップ」フォルダ等を含みます）の配下には展開しないでください。
監査ログ・トースト通知機能が正しく動作しなくなることを確認しています。
「C:\OpenInputBridge」のような、同期されないローカルのフォルダへの展開を推奨します。

パッケージ内のファイル
----------------------
- setup.bat
  セットアップのためのbatファイル

- OpenInputBridgeSetup.exe
　セットアップファイルの本体です。

- oib_kbd, oib_mou, Symbol
　OpenInputBridgeをbuildして作成したデバイスドライバとシンボルファイルです。
　これらのファイルは再配布不可です。デバイスドライバにはEV署名がついているものとなり、便宜上、評価可能な形にしているものです。

- redist
  LGPL-3.0ライセンスの interception.dllを便宜上格納しています。EV署名を付けたx64版とARM64版となります。
　ライセンスが異なるため別フォルダに格納しています。

- OibToastHelper.exe
- OibToastHelper.ico
  デバイスドライバが呼ばれたことを示すトースト表示用バイナリとアイコンファイルです。

- LICENSE
  ソースコードがMITライセンスであることを示すものです。

- README.md
  https://github.com/Applet-LLC/OpenInputBridge のREADMEです。
　より詳細なドキュメントとなっています。免責事項もご覧ください。
　日本語で書いてあるので、大変申し訳ありませんが、必要に応じて母国語に訳してください。

- oib-hide.bat
- oib-show.bat
- oib-game.ps1
- OibCtl.exe, OibCtl-arm64.exe
  コントロールデバイスを一時的に隠すためのツールです。使い方は「コントロールデバイスを
  隠す (OibCtl)」を参照してください。

- README.en-US.txt
- README.ja-JP.txt
  本 README です。

監査ログ・トースト通知
--------------------------------------
setup.batでインストールすると「監査ログ」「トースト通知」が有効となります。

Interception互換のデバイスをどのプロセスが開いたかをWindows標準のセキュリティイベントログに記録し、その発生をデスクトップのトースト通知でその場でお知らせします。

具体的には
「イベントビューアー → Windowsログ → セキュリティ」を開き、イベントID 4656、 ObjectNameが\Device\interceptionNN（NNは00〜19の数字）になっているものを探してください。プロセス名が意図したプロセスかどうかを確認してください。心当たりのないプロセス名が 記録されていた場合、そのプロセスが実際にInterceptionプロトコル互換のキー/マウス入力を 観測・注入できる状態にあることを意味します。

信頼している特定のソフトウェアについて通知だけを表示したくない場合は、管理者権限の
コマンドプロンプトから以下のように操作してください。
なお、セキュリティイベントログへの記録はホワイトリスト登録の有無に関わらず継続します。

ホワイトリストに設定する場合
    OpenInputBridgeSetup.exe --allow-process "C:\full\path\to\app.exe"

ホワイトリストから削除する場合
    OpenInputBridgeSetup.exe --disallow-process "C:\full\path\to\app.exe"

現在のホワイトリスト一覧表示
    OpenInputBridgeSetup.exe --list-allowed-processes


コントロールデバイスを隠す (OibCtl)
----------------------------------
「interception」という名前のデバイス (コントロールデバイス \\.\interception00 など)
が存在すると起動しないゲームがあります。OibCtl は、ドライバをロードしたまま、それらの
デバイスを隠し、あとで再び表示します。隠している間も、キーボードとマウスの入力は通常
どおり使えます。使えなくなるのは、Interception互換の捕捉と注入だけです。

このzipを展開したフォルダ (インストール先) にあるファイル:
- oib-hide.bat   コントロールデバイスを隠す
- oib-show.bat   再び表示する
- oib-game.ps1   隠して、ゲームを起動し、終了したら再び表示する
                 (管理者権限のPowerShellで実行します)
- OibCtl.exe     本体 (status、hide、show、run、guard)
  引数なしで起動すると、簡単なダイアログが開きます。
  ARM64のPCでは OibCtl-arm64.exe が使われます。

注意: oib-game.ps1 と「OibCtl run」で起動したゲームは、管理者権限で動作します
(管理者権限のプロセスから起動するため)。管理者権限での起動を嫌うゲームでは、
「OibCtl guard <プロセス名>」で隠したうえで、ゲームは通常どおり (通常権限で)
起動してください。ゲームが終了すると、自動で再び表示します。

管理者権限が必要です (バッチは自動で昇格を求めます)。
Interception クライアント (リマップツールなど) がデバイスを開いている間は、隠せません。
そのツールを先に終了してから、隠してください。
状態は保存されません。再起動のたびに、表示された状態に戻ります。
ドライバ 1.03 以降が必要です。


ARM64のPCについて
-----------------
ARM64のPC (Snapdragon X搭載のSurface、Copilot+ PCなど) にも対応しています。

- 対応OSは Windows 11 (ARM64) のみです。Windows 10 for ARM64 は非対応です。
- 「setup.bat」を実行すれば、PCのアーキテクチャを自動で判定し、ARM64の場合はネイティブの
  「OpenInputBridgeSetup-arm64.exe」を使用します。通常は意識する必要はありません。
- OpenInputBridgeSetup.exe (x64版) を直接実行しないでください。ARM64のPCでは、x64版を
  エミュレーションで動かすと、ドライバのインストールに失敗します。
  このドキュメントで「OpenInputBridgeSetup.exe」と表記している箇所は、ARM64のPCでは
  すべて「OpenInputBridgeSetup-arm64.exe」に読み替えてください (引数と動作は同じです)。
- ARM64用のドライバは、oib_kbd\arm64、oib_mou\arm64 にあります。
  インストーラが、PCのアーキテクチャに合うほうを自動で選びます。
- クライアント用の interception.dll は、redist\arm64 にあります。ARM64のネイティブな
  プロセス用です。x64のアプリは、Windowsのエミュレーションで動作するため、
  redist\x64 の interception.dll を使ってください。
- コントロールデバイスを隠すには、OibCtl-arm64.exe を使います。oib-hide.bat、
  oib-show.bat、oib-game.ps1 は、PCに合うほうを自動で選びます。
- この評価版のドライバは、テスト署名版またはEV署名版です。ARM64のPCでも、テスト署名モード
  (bcdedit /set TESTSIGNING ON、BitLocker/セキュアブート未使用) が必要です。
  Windows 11のスマートアプリコントロールが有効だと、テスト署名のドライバや、署名の
  ないバイナリがブロックされることがあります。その場合は、スマートアプリコントロールを
  オフにしてください (一度オフにすると、再度オンには戻せません)。
- WHQL署名が付いたデバイスドライバ (x64、ARM64の両方) は、「購入」の項に記載の
  Subscription版、Pro版で入手できます。WHQL署名版は、テスト署名モードが不要です。

アンインストール
----------------
OpenInputBridgeSetup.exe /uninstallを管理者権限のプロンプトで
実行し、その後、PCを再起動してください。

デバイスドライバのアンインストールには、pnputil -d oemXX.infは使用しないでください。不完全にアンインストールが実施され、再起動後、キーボードやマウスが使用不可となります。


購入
--------------
WHQL署名が付いたデバイスドライバは、以下のサブスクリプション版あるいは
Pro版を購入すると入手可能です。ご検討ください。

https://applet.gumroad.com/l/hbxqex
OpenInputBridge-Subscription
3か月ごとの課金となります。

https://applet.gumroad.com/l/xsggij
OpenInputBridge-Pro
1回払いとなります。

また、無料で御試用されたい場合、以下から試用ライセンスキーを入手してください。

https://applet.gumroad.com/l/ksqzgt
OpenInputBridge-Subscription Evaluation License Key
上記、OpenInputBridge-Subscriptionの試用ライセンスキーを発行しています。
無料で6日間だけ試すことが出来ます。


ソースコード
------------
https://github.com/Applet-LLC/OpenInputBridge

ソースコードは、MIT Licenseです。
zipファイルに同梱されたデバイスドライバは、評価用のものであり
再配布不可です。


免責事項
--------
本ソフトウェアのソースコード、および生成物であるバイナリ(EV署名版、WHQL署名版を入れたサブスクリプション版、試用ライセンスを用いたサブスクリプション版、Pro版を含む)を使用して、何らかの不利益や事故が発生したとしても、その責任は開発者や販売元ではなく、利用者にあります。例えば他のアンチウィルスソフトやアンチチートソフトによって、本ドライバが阻害されるようなことがあっても、善処には努めますが、それに対して改善を約束することはできません。なお、バグなどが起因して不具合に遭遇した場合、改良可能な不具合であれば、誠意をもって改善に努めたいと思います。


更新履歴
--------
1.03 2026-12-22
　- Windows 10 (x64、バージョン1607以降) に対応しました。
　 Windows 10用ドライバ(KMDF 1.19版)を別に用意しました。

　- コントロールデバイスを一時的に隠す OibCtl を追加しました。
　 Interceptionのデバイスが存在すると起動しないゲームのために、ドライバを
　 ロードしたまま、\\.\interceptionNN を隠したり、元に戻したりできます。
　 oib-hide.bat / oib-show.bat / oib-game.ps1 も同梱しています。
　 使い方は「コントロールデバイスを隠す (OibCtl)」を参照してください。

1.01 2026-09-16
　- ARM64対応
　- redistフォルダ LGPL-3.0ライセンス interception.dllを便宜上格納

　- interceptionのデバイスドライバと同時利用評価のために、レジストリ設定にて、コントロールデバイス名変更機能追加
   https://github.com/Applet-LLC/OpenInputBridge/blob/main/tests/device_name_base_oib.reg を使うと
　 interceptionXXを、oibXXに変更します。

　- デバイスドライバ:
　 IOCTL_SET_EVENT の ObReferenceObjectByHandle AccessMode のバグを修正

  - その他:
　 OSS版 セキュアブート、BitLocker、スマートアプリコントロール有効だとインストール中止機能追加
　 サブスク版 試用ライセンス対応
   Windows 10インストール不可を明記


1.00 2026-08-20
  初版リリース


販売・開発元
------------
Applet LLC
https://appletllc.com/ appletllc@gmail.com

