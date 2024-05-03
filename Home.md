# KDB-WiFi-Clock01

## KDB-WiFi-Clock01とは
黒猫電脳研究室のKDB(Kuroneko Dennou kenkyuushitsu Board)シリーズに属する作品である。<BR>
ワンボードモジュールと7セグメントLEDモジュールのみで、WiFiを使った時計機能・タイマ機能を使用できる。
時刻はWiFiを通じてNTPサーバと1024秒ごとに時刻を同期する。<BR>
時刻表示は24時間モードと12時間モード、タイムゾーンが設定できるので世界時計として使用可能。<BR>
また、4chのウィークリータイマを搭載(トライステート社キット相当)。<BR>

## 開発環境、最小限必要なハードウェア
・開発環境：[esp-idf ver.5.1.2](https://dl.espressif.com/dl/esp-idf/)<BR>
・ESP32-WROOM-32Eマイコンボード：([AE-ESP32-WROOM-32E-MINI](https://akizukidenshi.com/catalog/g/g116108/)など)<BR>
・SPI(3線式) LED Module 8 Digital：([8桁赤色7セグLEDモジュール](https://akizukidenshi.com/catalog/g/g106681/)など)<BR>
　1段で時刻、2段で日付まで表示できる。<BR>
・電源：+5V 1A以上

## 動作モード
・セットアップモード<BR>
　ESP32はアクセスポイント(AP)として動作。スマホなどから接続して設定画面にアクセスできるようにする。<BR>
　(WiFiルータに接続するSSIDやパスワードの設定時に使用)<BR>
<BR>
・通常モード<BR>
　ESP32はステーション(WiFiルータなど)に接続する機器として動作。<BR>
　(WiFi時計として動作させる場合に使用)
## ピン機能
・選択入力<BR>
　IO4 通常はオープン。GNDとショート状態で起動するとセットアップモードになる。<BR>
　　通常モード動作中にGNDとショートすると、2秒ごとに自IPアドレス、サブネットマスク、ゲートウェイのアドレスを表示(アドレス確認用)<BR>
　　DHCPとスタティックの状態を見分けるため、スタティック運用ではIP,NM,GWに.表示が付加される。<BR>
　IO5 通常はオープン。GNDとショート状態で起動するとIPアドレスを固定で使用する(DHCPを使用しない)。<BR>
　IO34 7セグメント検出。L時未接続。(7セグメントに時刻情報を出力しない)。表示OFFより優先される。<BR>
　IO35 7セグメント表示OFF。就寝時などに表示をしないようにして電流消費を抑える。<BR>
<BR>
・タイマ出力<BR>
　IO16 タイマ1出力(出力時H)<BR>
　IO17 タイマ2出力(出力時H)<BR>
　IO18 タイマ3出力(出力時H)<BR>
　IO19 タイマ4出力(出力時H)<BR>
<BR>
・状態出力<BR>
　Wi-Fi: セットアップモードでは、WiFi時計に接続すると点灯<BR>
　　　　通常モードでは、WiFiルータなどに接続すると点灯<BR>
　IP: 通常モードで、IPアドレスが割り当てられると点灯<BR>
　SYNC: 通常モードで、NTPサーバから時刻取得(補正)すると1秒間ONする<BR>
<BR>
## セットアップモード
IO4をGNDとショート状態で起動するとセットアップモードになる。<BR>
LEDモジュールにはバージョン表示をしたあと、AP Mode SetupとIPアドレス192.168.4.1を1秒ごとに切替表示。<BR>
スマホなどから、アクセスポイント[KDBWiFiClock01AP]に接続。<BR>
![wifi](https://github.com/junneko/WiFiClock01/assets/6045304/e0148e20-13dc-434e-8445-557862704793)<BR>
このモードは基本的に組み立て初期にWiFiアクセスポイントに接続設定するためのもの。<BR>
<BR>
Webブラウザで192.168.4.1にアクセスすると、設定画面が表示される。<BR>
(場合によっては、モバイル通信を切らないと表示されないことがある)<BR>
通常モードでも、IPアドレスにアクセスすれば、同様にして設定画面が表示できる。<BR>
![setup](https://github.com/junneko/WiFiClock01/assets/6045304/88bbfb9e-f7df-4f99-8d77-bf068b1f8cc0)<BR>
<BR>
基本セットアップ画面<BR>
![Screenshot_20240309-205420745](https://github.com/junneko/WiFiClock01/assets/6045304/3915803c-2c91-41b7-b1ca-0de3cd19d327)<BR>
通常モードで接続するステーションのSSIDやパスワード、IPアドレス固定で使うときの設定、タイムゾーン、12/24時間表示が設定できる。<BR>
初期は、192.168.1.100/24,ゲートウェイやDNSサーバは192.168.1.1で登録されている<BR>
<BR>
NTPサーバ指定画面<BR>
![Screenshot_20240309-205439433](https://github.com/junneko/WiFiClock01/assets/6045304/6641d9e9-f64f-46a3-895b-ca7a112ebc06)<BR>
時刻を取得するNTPサーバを設定する。初期は、この3つが登録されている。<BR>
<BR>
ウィークリータイマ設定画面<BR>
![Screenshot_20240309-205505536](https://github.com/junneko/WiFiClock01/assets/6045304/e2e3ffda-150e-4755-8e5d-18bf2d2c9a5c)<BR>
タイマ1～4個別に、動作モード、動作曜日(複数選択可)、ON時刻、OFF時刻を設定することができる。<BR>
<BR>
ステータス画面<BR>
![Screenshot_20240309-205534188](https://github.com/junneko/WiFiClock01/assets/6045304/852b0bba-aeff-4d25-aab6-54484efc799d)<BR>
KDB-WiFi-Clock01の状態が表示される。