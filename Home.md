# CommonSourceCodeProject

## 概要

- このレポジトリは武田さんが作成されたエミュレータ[Common Source Code Project](http://takeda-toshiya.my.coocan.jp/common/index.html)に対して下記要素が追加されたものです
  - Android 対応 by [Nochi](https://github.com/shikarunochi)
  - Android 各種機能拡張対応 by [Medamap](https://github.com/medamap)
  - Unity 対応 by [Medamap](https://github.com/medamap)
  - MIDI 対応 by [kuran-kuran](https://github.com/kuran-kuran/CommonSourceCodeProject) （別レポジトリです）
  - 各種バグフィックス by [すーぱーたーぼ](https://x.com/SuperturboZ)

## 開発環境構築手順

1. ローカルストレージにレポジトリを clone する（https://github.com/medamap/CommonSourceCodeProject.git）
   1. ここでは D:\Projects\EmulatorProject 配下にインストールするとします、各自読み替えてください
1. [Android Studio](https://developer.android.com/studio?hl=ja) をインストール
1. Android Studio でプロジェクトフォルダを開く（D:\Projects\EmulatorProject\CommonSourceCodeProject\androidstudio）
   1. 開いた後 Gradle Project のインポートが完了するまでしばらく待つ
   1. 左上の4本線のアイコンをクリック → Build → Select Build Valiant をクリック
      - ![image](https://github.com/user-attachments/assets/76338edf-21f0-4e6b-b6e2-88cd281c9289)
   1. Build Valiant のウインドウが表示されるので x1turboRelease とビルドしたいアーキテクチャ（今回は x86_64）を選択
      - ![image](https://github.com/user-attachments/assets/2afc3196-3c7b-4300-bb05-717d91e3789b)
   1. 画面右の Device Manager のアイコンをクリックする
      - ![image](https://github.com/user-attachments/assets/8facaa11-36fd-4021-af12-039f5310d8e0)
   1. ＋マークのアイコン(Add a new device)をクリックする
      - ![image](https://github.com/user-attachments/assets/a88137a6-6bca-4f68-875e-c63ce115d79e)
   1. Create Virtual Device をクリックする
      - ![image](https://github.com/user-attachments/assets/7ad88a74-462a-4ecb-9581-e01c6225d59f)
   1. Select Hardware の左下のボタン New Hardware Profile をクリック
      - ![image](https://github.com/user-attachments/assets/206b683e-0eeb-43ea-91c5-0a381b54dfc3)
   1. Device Name を CSCP、Device Type を Phone/Tablet、Screen size を 11、Resolution を 1080 x 1920、RAM を 4096 に設定し Finish をクリック
      - ![image](https://github.com/user-attachments/assets/1caf2db6-5c14-4816-85ec-5a868d5882ab)
   1. Select Hardware で Tablet → CSCP → Next をクリック
      - ![image](https://github.com/user-attachments/assets/432635a0-a946-460e-a8d3-365a49f517bf)
   1. System Image を下にスクロールさせ、Nougat の名前の右隣のダウンロードマークを押し、OS を取得し、完了したら Finish をクリックする
      - ![image](https://github.com/user-attachments/assets/e4036cc1-316d-4ec6-8189-da09e91a1ef3)
      - ![image](https://github.com/user-attachments/assets/d89b0bc2-dedd-49a5-b938-00ab51973538)
      - ![image](https://github.com/user-attachments/assets/ad6646c4-e47f-4fd3-9b0c-a85281dd7d2a)
   1. System Image で Nougat を選択し Next をクリック
      - ![image](https://github.com/user-attachments/assets/6fadfee1-855d-4eb9-9b4a-742912c74705)
   1. Graphics を Hardware に変更して Finish をクリック
      - ![image](https://github.com/user-attachments/assets/152b3d37-a8cb-421a-8903-f745a8c9ea83)
   1. Device Manager の CSCP API 24 の再生ボタン（▷）をクリックして仮想デバイスを起動する
      - ![image](https://github.com/user-attachments/assets/26246836-cac1-4e0d-a186-db6f91938af0)
   1. Ctrl+Alt+S で設定ウインドウを開き Build,Execution,Deployment → Build Tools → Gradele をクリック
      - ![image](https://github.com/user-attachments/assets/8e81c039-32e1-4e72-aed8-c84d008e2b29)
   1. Gradle JDK で　Download JDK... をクリック
      - ![image](https://github.com/user-attachments/assets/6912d951-af18-46f8-9e85-29113d4d426c)
   1. バージョン 17 を選択する
      - ![image](https://github.com/user-attachments/assets/8568bb77-47f0-40e9-8c18-1f561a4e62cb)
   1. Amazon の 17.0.* の JDK を選択し Download をクリック
      - ![image](https://github.com/user-attachments/assets/682bd19f-e9f4-4fd4-a223-040770647635)
   1. Download 完了後 OK をクリック
      - ![image](https://github.com/user-attachments/assets/92e00235-3171-4f84-aedd-7fbc9bd4c211)









