# SERA — BREAK CIRCUIT

2026-12-28 制作。ジャングル、ドラムンベース、アンビエント、サイバーエレクトロニックを融合した戦闘用インスト全10曲。

- [SERAポータルのBGM一覧](https://shejklgaia-png.github.io/Create_Tool/music/) から試聴できます。
- `mp3/` は試聴用（曲末に余韻あり）、`godot/audio/sera_break_circuit/` はゲーム用のループOGGとGodotインポート設定です。
- ゲーム本体の再生設定には未接続です。採用する場合は、`godot/audio/` 以下をプロジェクトの `res://audio/` に取り込み、対象OGGを AudioStreamPlayer の stream に設定します。Loop を有効、Loop Offset を0秒に設定します。
- **演出用4レイヤー分離版（10曲・40 OGG）** は [SERA本体リポジトリ](https://github.com/shejklgaia-png/-/tree/main/BGM/break_circuit/stems) に保存。ドラム、ベース、シンセ、アンビエントの個別音量で演出を構成できます。[音源・同期再生・演出設定の案内](https://github.com/shejklgaia-png/-/blob/main/BGM/break_circuit/stems/README_ja.md)。元ミックスからの推定分離です。
- 曲ごとの秒数、ハッシュ、相対パスは [album.json](album.json) を参照してください。

| # | 曲名 | BPM | 試聴 | 1ループ | 使用場面の例 | 音源 |
|---:|---|---:|---:|---:|---|---|
| 1 | Glassline | 172 | 1:54 | 1:29 | 雨の高架街・初戦 | [MP3](mp3/01_Glassline.mp3) / [OGG](godot/audio/sera_break_circuit/01_Glassline.ogg) |
| 2 | Hex Maw | 176 | 1:51 | 1:38 | 重装機との接近戦 | [MP3](mp3/02_Hex_Maw.mp3) / [OGG](godot/audio/sera_break_circuit/02_Hex_Maw.ogg) |
| 3 | Tidal Memory | 164 | 2:00 | 1:28 | 水没都市・防衛戦 | [MP3](mp3/03_Tidal_Memory.mp3) / [OGG](godot/audio/sera_break_circuit/03_Tidal_Memory.ogg) |
| 4 | Phase Thief | 180 | 1:59 | 1:47 | 高速機との一騎打ち | [MP3](mp3/04_Phase_Thief.mp3) / [OGG](godot/audio/sera_break_circuit/04_Phase_Thief.ogg) |
| 5 | Amber Guard | 170 | 2:07 | 2:04 | 相棒を守る戦い | [MP3](mp3/05_Amber_Guard.mp3) / [OGG](godot/audio/sera_break_circuit/05_Amber_Guard.ogg) |
| 6 | Null Sanctum | 160 | 2:04 | 1:30 | 機械聖堂・守護者戦 | [MP3](mp3/06_Null_Sanctum.mp3) / [OGG](godot/audio/sera_break_circuit/06_Null_Sanctum.ogg) |
| 7 | Skyhook | 178 | 2:00 | 1:48 | 空中追撃戦 | [MP3](mp3/07_Skyhook.mp3) / [OGG](godot/audio/sera_break_circuit/07_Skyhook.ogg) |
| 8 | Iron Swarm | 182 | 1:58 | 1:51 | 無人機の群れとの乱戦 | [MP3](mp3/08_Iron_Swarm.mp3) / [OGG](godot/audio/sera_break_circuit/08_Iron_Swarm.ogg) |
| 9 | Whiteout | 168 | 2:09 | 1:31 | 雪原の決闘 | [MP3](mp3/09_Whiteout.mp3) / [OGG](godot/audio/sera_break_circuit/09_Whiteout.ogg) |
| 10 | Last Relay | 174 | 2:27 | 2:18 | セラとクレートの最終決戦 | [MP3](mp3/10_Last_Relay.mp3) / [OGG](godot/audio/sera_break_circuit/10_Last_Relay.ogg) |

制作時にGodot 4.8のヘッドレス環境でループ再生を確認済み。今回の登録作業ではゲーム本体・APK・既存の選曲設定を変更していません。
