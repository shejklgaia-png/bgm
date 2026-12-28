# SERA / 拠点曲・淡白版

[9曲を試聴](https://shejklgaia-png.github.io/Create_Tool/music/?group=hub&mix=plain)　・　[前作と聴き比べる](https://shejklgaia-png.github.io/Create_Tool/music/?group=hub&mix=plainpair)　・　[ゲームの現行曲と比較](https://shejklgaia-png.github.io/Create_Tool/music/?group=hub&mix=compare)　・　[音源とループ位置の一覧](album.json)

各拠点3曲、合計 15:45。低音と短いフレーズを中心にした静かなアレンジです。ドラムと環境音を外し、反響を短くしました。曲の長さ、テンポ、ループ位置は[風の通る拠点](../weathered/README.md)と同じです。

## [初期拠点](https://shejklgaia-png.github.io/Create_Tool/music/?hub=starter&mix=plain)

| 曲名・MP3 | 時間 | 拍の目安（BPM） | ゲーム用 | ループ開始 |
|---|---:|---:|---|---:|
| [トタン屋根の夜](starter/starter-01.mp3) | 1:49 | 88 | [OGG](godot/starter/starter-01.ogg) | 21.818188 秒 |
| [ふたりぶんの工具](starter/starter-02.mp3) | 1:39 | 87 | [OGG](godot/starter/starter-02.ogg) | 11.034479 秒 |
| [灯りを消さずに](starter/starter-03.mp3) | 1:47 | 90 | [OGG](godot/starter/starter-03.ogg) | 21.333333 秒 |

- **トタン屋根の夜**　低音を残しながら、ファとソを少し離して弾きます。
- **ふたりぶんの工具**　短い弦の音を、拍の少し後ろに二つずつ置きました。
- **灯りを消さずに**　同じドを残し、低い音だけがゆっくり移ります。

## [BASE](https://shejklgaia-png.github.io/Create_Tool/music/?hub=base&mix=plain)

| 曲名・MP3 | 時間 | 拍の目安（BPM） | ゲーム用 | ループ開始 |
|---|---:|---:|---|---:|
| [クレートの朝仕事](base/base-01.mp3) | 2:12 | 87 | [OGG](godot/base/base-01.ogg) | 22.068958 秒 |
| [炉のそばで](base/base-02.mp3) | 1:50 | 87 | [OGG](godot/base/base-02.ogg) | 22.068958 秒 |
| [三本の作業腕](base/base-03.mp3) | 1:39 | 87 | [OGG](godot/base/base-03.ogg) | 11.034479 秒 |

- **クレートの朝仕事**　8小節で一周する低音に、短い裏拍を添えました。
- **炉のそばで**　丸いエレピの二音を少し離して重ねます。
- **三本の作業腕**　三つの短い音を置いて、次の小節を空けました。

## [NEXUS](https://shejklgaia-png.github.io/Create_Tool/music/?hub=nexus&mix=plain)

| 曲名・MP3 | 時間 | 拍の目安（BPM） | ゲーム用 | ループ開始 |
|---|---:|---:|---|---:|
| [検査リングの青](nexus/nexus-01.mp3) | 1:25 | 90 | [OGG](godot/nexus/nexus-01.ogg) | 21.333333 秒 |
| [換装シーケンス](nexus/nexus-02.mp3) | 1:36 | 90 | [OGG](godot/nexus/nexus-02.ogg) | 10.666667 秒 |
| [ゲートが開く前に](nexus/nexus-03.mp3) | 1:47 | 90 | [OGG](godot/nexus/nexus-03.ogg) | 21.333333 秒 |

- **検査リングの青**　低いファの上に、ラとドがときどき入ります。
- **換装シーケンス**　高さの違う二つの電子音を続けて鳴らします。
- **ゲートが開く前に**　ファとドを長く残し、ときどき一音だけ動かします。

## ループ設定

試聴用MP3は曲末でフェードします。Godot用OGGは48 kHzのステレオです。Loop を有効にし、Loop Offset に表の秒数を設定すると、イントロ後の区間を繰り返せます。LOOPSTARTとLOOPENDはサンプル単位です。ゲーム本体とAPKは未変更です。
