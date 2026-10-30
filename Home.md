# coax フォーク版の日本語ガイド

Sony torne（CECH-ZD1 J）をcoaxで使うための導入手順と、受信安定化版の情報をまとめています。

## 初めて導入する方

**[WindowsでtorneをUSB接続し、TVTestで視聴する手順](Windows-Setup-JA)** を順番に進めてください。必要なファイル、WinUSBの導入、INIの配置、チャンネルスキャン、映らない場合の切り分けまで説明しています。

この手順はWindowsパソコンにtorneを直接つなぐ場合のものです。LinuxサーバーのMirakurunへ接続済みのチューナーをWindowsから見る場合は、Mirakurun対応の別のBonDriverを使用します。

## ダウンロード

- [v0.1.1 Releaseと更新履歴](https://github.com/aki0429/coax/releases/tag/v0.1.1)
- [coax本体：Windows x64](https://github.com/aki0429/coax/releases/download/v0.1.1/coax_Windows_amd64.zip)
- [BonDriver再接続修正版＋INI：Windows x64](https://github.com/aki0429/coax/releases/download/v0.1.1/BonDriver_coax_reconnect_Windows_amd64.zip)
- [INIのみ](https://github.com/aki0429/coax/releases/download/v0.1.1/BonDriver_coax.ini)

2026年10月30日に、BonDriver ZIPへINIのひな形と配置手順を追加しました。初回配布での同梱漏れについてお詫びします。詳細はReleaseの「お詫びと訂正」をご覧ください。既存の動作するINIは上書きせず残してください。

## 対応範囲

このガイドの対象はCECH-ZD1 Jと64bit版Windows・TVTestです。torneは地上デジタル（ISDB-T）用です。ISDB-CのトランスモジュレーションやBS/CSの受信機能を追加するものではありません。

## 関連資料

- [上流coax](https://github.com/Till0196/coax)
- [上流BonDriver_coax](https://github.com/Till0196/BonDriver_coax)
- [このフォークの受信安定化の記録](https://github.com/aki0429/coax/blob/v0.1.1/docs/boards/cech-zd1j-stability.md)

最終更新：2026-10-30
