# BPSR_CombatAnalyzer

Blue Protocol: Star Resonance / 星痕共鸣 Full Rust DPS Meter

[日本語](#日本語) | [English](#english)

---

## 日本語

### 動作環境

- **対応OS**: Windows 10 / 11 (64-bit)
- **必須コンポーネント**:
  - **[Npcap](https://npcap.com/)**（Windows用パケットキャプチャドライバ。通常のインストール手順で問題ありません）

### 起動方法・初期設定

1. ダウンロードした zip ファイルを任意のフォルダに解凍します。
   - `bpsr_overlay.exe` と同じ階層に `assets/`・`plugins/` を置いたままにしてください。
2. フォルダ内の **`bpsr_overlay.exe`** をダブルクリックして起動します。
   - 環境によっては、パケットキャプチャのために**管理者権限での起動**が必要になる場合があります。
3. Control Hub 画面右上の `LANG: JP / EN` ボタンで表示言語を切り替えられます。
4. 計測が始まらない場合は、Control Hub の「通信キャプチャ」欄でゲーム通信に使用している NIC アダプタを選択し、「Live 接続開始」を押してください。

### 主な機能

- **DPS / HPS / TPS / BPS メーター**: 軽量の戦闘メーターです。
- **バフ・ステータスオーバーレイ**: 標準的なバフ・ステータス表示コンテナです。
- **エネミーマネージャー**: 簡易版のため、機能は最低限です（ブレイク・討伐pt等）。
- **Combat Report**: 戦闘時の詳細レポートを確認できます。
  - メーター行のクリックからも開けます。
  - 「他エンティティBuff履歴を記録」はレイド等の大人数コンテンツで負荷が高くなる可能性があるため、必要に応じて切り替えてください。
- **スキル / バフ検索・上書きカタログ**: Control Hub のタブから名称等の確認・上書きができます。
- **eval システム**: 各流派向けの専用計算プラグインを使ってシミュレーションを行い、個別のバフ等の価値を確認できます。
  - 現在は **乱風型 (Skyward)**（S4 データ）のみ同梱しています。
  - 一部の許可した開発者によって提供された各流派向け計算プラグインを、更新時に順次同梱する予定です。

#### ショートカットキー

- `Ctrl + Shift + L`: オーバーレイのクリック透過・位置固定ロックを切り替え
- `Ctrl + Shift + H`: メーターの表示 / 非表示を切り替え

### データ管理・更新・アンインストール

- ユーザー設定は `config/`、戦闘セッション履歴は `sessions/` に保存されます。
- 新しいバージョンへ更新する際、設定や履歴を引き継ぎたい場合は `config/` や `sessions/` を新しいフォルダへコピーしてください。
- アンインストールする場合は、解凍したフォルダごと削除してください。

### ソースコードについて・連絡先

開発中に確認されたサーバー側のバフ多重計上バグを意図的に引き起こすことを目的とした場合、本ソフトウェアを改変することでその開発を補助する可能性があるため、ソースコードの公開は見送らせていただきます。

個別にソースコードをお求めの場合やお問い合わせは、以下の X アカウントのリンクから Discord サーバーへお越しください。

- X: <!-- TODO: XアカウントのURLを記載 -->`https://x.com/<your_handle>`（プロフィール等のリンクから Discord サーバーへ参加してください）

### 免責事項

- ゲームの名称・データ・画像等の権利は、それぞれの権利者に帰属します。
- 本ツールの利用によって生じたいかなる被害・損害についても、開発者は責任を負いません。

### 謝辞・ライセンス

本ソフトウェアの開発では、パケット解析およびその処理について以下を主要な参照元としています。

- [BPSR-ZDPS](https://github.com/Blue-Protocol-Source/BPSR-ZDPS)
- [StarResonanceDps](https://github.com/kokoukohiro/StarResonanceDps)
- [StellarResonanceModSystem](https://github.com/StellarProtocol/StellarResonanceModSystem)

また、UI・画像・masterdata などで BPSR-ZDPS からの流用をしています。サードパーティ製プロジェクトのライセンス表記は同梱の [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) をご覧ください。

---

## English

### System Requirements

- **OS**: Windows 10 / 11 (64-bit)
- **Required Component**:
  - **[Npcap](https://npcap.com/)** (Windows packet capture driver; standard installation works)

### Getting Started

1. Extract the downloaded zip archive to any folder.
   - Keep `assets/` and `plugins/` in the same directory as `bpsr_overlay.exe`.
2. Double-click **`bpsr_overlay.exe`** to launch the application.
   - Depending on your environment, you may need to **run it as administrator** for packet capture.
3. You can switch the UI language between Japanese and English using the `LANG: JP / EN` button in the top-right corner of the Control Hub.
4. If live tracking does not start automatically, select the NIC adapter used for game traffic in the Control Hub's Packet Capture section and click **Start Live**.

### Features

- **DPS / HPS / TPS / BPS Meter**: A lightweight combat meter.
- **Buff / Status Overlay**: Standard buff and status containers.
- **Enemy Manager**: A minimal version with basic functionality (break & score tracking).
- **Combat Report**: Inspect detailed combat reports.
  - Can also be opened by clicking a row on the meter.
  - Recording other entities' buff history may increase load in large raids; toggle it in the Control Hub as needed.
- **Skill / Buff Catalog**: Search and override skill/buff labels from the Control Hub tab.
- **eval System**: Run simulations using dedicated spec plugins to evaluate the value of individual buffs and modifiers.
  - Currently, only **Gale Lancer (Skyward)** (S4 data) is bundled.
  - Calculation plugins for additional specs provided by selected authorized developers will be bundled in future updates.

#### Hotkeys

- `Ctrl + Shift + L`: Toggle overlay click-through and position lock
- `Ctrl + Shift + H`: Toggle meter visibility

### Data, Updates, and Uninstalling

- User settings are saved under `config/`, and combat session history is saved under `sessions/`.
- When updating to a new release, copy `config/` and/or `sessions/` to the new folder if you want to keep your settings and history.
- To uninstall, simply delete the extracted folder.

### Source Code & Contact

Public release of the source code is currently withheld because modifying this software could assist in intentionally reproducing a server-side buff double-counting bug discovered during development.

If you would like to request access to the source code or get in touch, please join our Discord server via the link on the X account below:

- X: <!-- TODO: Replace with your X account URL -->`https://x.com/<your_handle>` (follow the Discord invite link on the profile)

### Disclaimer

- All rights to the game's name, data, images, and related assets belong to their respective owners.
- The developer assumes no responsibility or liability for any damages or losses resulting from the use of this tool.

### Acknowledgements & Third-Party Licenses

This software primarily references the following projects for packet parsing and processing:

- [BPSR-ZDPS](https://github.com/Blue-Protocol-Source/BPSR-ZDPS)
- [StarResonanceDps](https://github.com/kokoukohiro/StarResonanceDps)
- [StellarResonanceModSystem](https://github.com/StellarProtocol/StellarResonanceModSystem)

UI designs, images, and master data are also reused from BPSR-ZDPS. See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) for third-party license notices.
