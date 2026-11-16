2026/11/16 より前に出荷された製品の情報です。最新の情報は[こちら](../wiki/OSイメージ)を参照してください。

ここでは、Pi-protect 用の SD カードの OS イメージに関する技術資料等を公開しています。  

## 概要
OS には Raspberry Pi OS (Raspbian) を採用し、Pi-protect の動作に必要なツールをセットアップしています。  

* 4G/LTE のネットワークの管理に NetworkManager を使用しています  
使用する SIM に応じて[接続設定](https://github.com/mechatrax/4gpi/wiki/その他#接続設定)を行ってください。  

* ファイアウォールに ufw を使用しています  
標準で 4GPi の受信ポートをブロックしています。  

* 簡易 UPS 基板を使用するために sleepi3-monitor の設定を変更しています  
主電源が失われた際、安全にシャットダウンが行われます。詳細は[UPS設定](../wiki/ソフトウェア-slp3#1-UPS設定)を参照してください。  

## ダウンロード
OS のイメージファイルは次のリンク先からダウンロードできます。  
https://mechatrax.com/data/pi-protect/

## 初期ログイン情報カード
Pi-protect 用 microSD カードに付属している初期ログイン情報カードの .pdf ファイルを公開しています。  
次のリンクから直接ファイルをダウンロードできます。  
[初期ログイン情報カード](../raw/main/os/login_20221003.pdf)  

## リリースノート
詳細についてはリリースノートのリンク先を参照してください。  
[リリースノート](https://github.com/mechatrax/pi-protect/blob/main/os/Readme.md)

## その他
ansible を使用して同等の環境を構築することもできます。  
詳細はリンク先を参照してください。  
https://github.com/mechatrax/ansible-mechatrax-playbook

