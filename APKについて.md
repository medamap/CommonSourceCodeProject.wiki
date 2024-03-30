## 使用方法

- 起動に必要なBIOSやフォント等のファイルは Android の /sdcard/Download/emulator/機種名ROM/ に配置します
- フロッピーのイメージファイルは Android の /sdcard/Download/emulator/機種名ROM/DISK に配置します
- テープのイメージファイルは Android の /sdcard/Download/emulator/機種名ROM/TAPE に配置します
- 機種名にはエミュレータ名から記号を抜き小文字にしたものがはいります、X1turboZ なら /sdcard/Download/emulator/x1turbozROM/ になります
- 機種名は[機種別動作確認状況](機種別動作確認状況)を参照してください
- エミュレータを動作させるための ROM や FONT は実機のものをお使いいただくか、互換 ROM/FONT をご利用ください、互換 ROM/FONT 情報は[Emulator-BIOS-FONT-Info](https://github.com/medamap/Emulator-BIOS-FONT-Info)にあります
- Android端末はスペックに大小の差があるため、[設定変更アプリ](Android版設定機能) を使用して端末毎に設定を調整してください

## キーボード入力について

- 現在 Android 標準のキーボードではエミュレータを完璧に使いこなす事はできないと思います、そこで [Hacker's Keyboard](https://play.google.com/store/apps/details?id=org.pocketworkstation.pckeyboard) の登場です、このキーボードを使用すると記号やカーソル、ファンクションキー等が使えるようになりますので是非使いましょう
- Hacker's Keyboard は古いバージョンの Android でしか動作しないため、無理やり最新の Android で動かす裏ワザを適用する事で使用可能になります、[バーチャル美少女ねむ](https://twitter.com/nemchan_nel)氏の[Android 14に古いアプリ (Android 5以前) をインストールする方法](https://note.com/nemchan_nel/n/n8188c598e73d)を参照してください
- また、Hacker's Keyboard は作者のGitHub、[klausw/hackerskeyboard](https://github.com/klausw/hackerskeyboard/releases/tag/1.40.7)から APK をダウンロードが可能です

## 不具合が発生した時は

- もし問題が発生した場合は、私たちの[Issueトラッカー](https://github.com/medamap/CommonSourceCodeProject/issues)を通じて報告をお願いいたします（あなたのフィードバックはプロジェクトの改善に大いに役立ちます）

## ここのAPKの動作確認について

- 実機での起動確認は AQUOS SH-01K Android 8 で行いました
- 互換BIOSなどを用意できなかった機種も多数あり、確認できているのはBIOSやフォント無しでの起動のみとなります
