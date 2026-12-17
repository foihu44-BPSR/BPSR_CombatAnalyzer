# BPSR_CombatAnalyzer
BlueProtocol:Starresonance/星痕共鸣 Full Rust DPS Meter

## 謝辞
本ソフトウェアの開発ではパケット解析及びその処理について\
BPSR_ZDPS(https://github.com/Blue-Protocol-Source/BPSR-ZDPS)\
StarResonanceDps(https://github.com/kokoukohiro/StarResonanceDps)\
StellarResonanceModSystem(https://github.com/StellarProtocol/StellarResonanceModSystem)\
を主要な参照元としています。

また、UI及び画像、masterdataなどでZDPSからの流用をしています。

## 動作環境

* **対応OS**: Windows 10 / 11 (64-bit)
* **必須コンポーネント(パケット自動取得機能を利用する場合のみ)**:
  * **[Npcap](https://npcap.com/)**（Windows用パケットキャプチャドライバ）
    * ※シミュレーションや最適化の計算、手動でのインベントリ管理機能は Npcap なしでも動作しますが、モジュールの取得にはNpcapが必須となります。分からない場合はAIに聞いてください。

---

## 使い方・起動方法

1. ダウンロードした zip ファイルを任意のフォルダに解凍します。
2. フォルダ内の **`bpsr_overlay.exe`** をダブルクリックして起動します。


## 主な機能

* **DPS/HPS/TPS/BPSメーター**:軽量のDPSメーターです。
* **バフ・ステータスオーバーレイ**:標準的なバフオーバーレイです。
* **エネミーマネージャー**:簡易版なので機能は最低限です。
* **Combat Report**:戦闘時のレポートを確認できます。
* **evalシステム**:各流派向けの専用プラグインを作成する事でシュミレーションを行うことができます。個別のバフなどの価値を確認できます。現在は乱風型(Skyward)のみです。

## ソースコードについて

開発中に確認されたサーバー側のバフ多重計上バグを意図的に引き起こす事を目標とした場合、本ソフトウェアを改変することで開発を補助する可能性があるので見送らせていただきます。
個別にソースコードをお求めの場合はご連絡ください。(Discordでお伺いします)
