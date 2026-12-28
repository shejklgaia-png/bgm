# SERA / 風の通る拠点

[9曲を試聴](https://shejklgaia-png.github.io/Create_Tool/music/?group=hub&mix=weathered)　・　[前作と交互に聴き比べる](https://shejklgaia-png.github.io/Create_Tool/music/?group=hub&mix=pair)　・　[ゲームの現行曲と比較](https://shejklgaia-png.github.io/Create_Tool/music/?group=hub&mix=weatheredcompare)　・　[音源とループ位置の一覧](album.json)

3拠点各3曲、合計 15:45。かつて大勢が働いていた場所に、今はセラとクレートの作業音だけが響きます。

## アレンジの変更点

前作の[再構成版](../sanctuary/README.md)と同じ長さとテンポで、旋律を短い呼びかけに書き替えました。古いピアノとナイロン弦のギターにわずかな音程の揺れをつけ、休符の間に雨だれや鎖、遠くのリレーを思わせる打音が残るようにしました。

BASEでは8小節かけて動く低音、NEXUSではファ・ラ・ドと低音のオクターブの切り替えを引き継いでいます。明るい響きは残し、動きを止めた機械や広い空間を、伴奏の途切れや反響で表しました。

前作で取り込んだゲーム内の短い音色に、今回作った鍵盤と弦の音、風や空調の環境音を組み合わせています。初期拠点からNEXUSへ向かうほど、反響が長く残ります。

## [初期拠点](https://shejklgaia-png.github.io/Create_Tool/music/?hub=starter&mix=weathered)

| 曲名・MP3 | 時間 | BPM | ゲーム用 | ループ開始 |
|---|---:|---:|---|---:|
| [トタン屋根の夜](starter/starter-01.mp3) | 1:49 | 176 | [OGG](godot/starter/starter-01.ogg) | 21.818188 秒 |
| [ふたりぶんの工具](starter/starter-02.mp3) | 1:39 | 174 | [OGG](godot/starter/starter-02.ogg) | 11.034479 秒 |
| [灯りを消さずに](starter/starter-03.mp3) | 1:47 | 180 | [OGG](godot/starter/starter-03.ogg) | 21.333333 秒 |

- **トタン屋根の夜**　屋根を打つ雨粒と、音程が少し揺れるピアノ。短い旋律のあとに、雨がもう一度聞こえる間を置きました。
- **ふたりぶんの工具**　ギターが短く呼びかけ、離れたところから金属鍵盤が答えます。片方の返事だけが遅れる小節があります。
- **灯りを消さずに**　ガレージの隙間を風が抜けます。長く響くピアノと、弱く残るファの和音で明け方の光を描きました。

## [BASE](https://shejklgaia-png.github.io/Create_Tool/music/?hub=base&mix=weathered)

| 曲名・MP3 | 時間 | BPM | ゲーム用 | ループ開始 |
|---|---:|---:|---|---:|
| [クレートの朝仕事](base/base-01.mp3) | 2:12 | 174 | [OGG](godot/base/base-01.ogg) | 22.068958 秒 |
| [炉のそばで](base/base-02.mp3) | 1:50 | 174 | [OGG](godot/base/base-02.ogg) | 22.068958 秒 |
| [三本の作業腕](base/base-03.mp3) | 1:39 | 174 | [OGG](godot/base/base-03.ogg) | 11.034479 秒 |

- **クレートの朝仕事**　いつもの低音進行を残し、ところどころで止まるベルトコンベヤーのように伴奏の刻みを抜きました。古い鍵盤が短く鳴ります。
- **炉のそばで**　火の落ちた炉のそば。丸いギターの音が途切れると、遠くの鎖が揺れる音が残ります。
- **三本の作業腕**　三つずつの打音が少しずつ抜けて、離れた場所から最後の一音だけが返ってきます。

## [NEXUS](https://shejklgaia-png.github.io/Create_Tool/music/?hub=nexus&mix=weathered)

| 曲名・MP3 | 時間 | BPM | ゲーム用 | ループ開始 |
|---|---:|---:|---|---:|
| [検査リングの青](nexus/nexus-01.mp3) | 1:25 | 180 | [OGG](godot/nexus/nexus-01.ogg) | 21.333333 秒 |
| [換装シーケンス](nexus/nexus-02.mp3) | 1:36 | 180 | [OGG](godot/nexus/nexus-02.ogg) | 10.666667 秒 |
| [ゲートが開く前に](nexus/nexus-03.mp3) | 1:47 | 180 | [OGG](godot/nexus/nexus-03.ogg) | 21.333333 秒 |

- **検査リングの青**　空いた格納庫に青い輪が一つだけ点灯します。ファの低音を1オクターブ下げ、短い電子音を奥まで響かせました。
- **換装シーケンス**　留め具の二連打が左右に離れ、動きの止まったあとの空間に、かすかなリレーの音が残ります。
- **ゲートが開く前に**　遠くから響く鍵盤の合図と、まだ動く一つの端末。最後はファの和音に戻して出撃前の明るさを残しました。

## 再生設定

試聴用MP3は最後にフェードします。Godot用OGGはイントロを一度だけ再生し、曲末から指定位置に戻る構成です。48 kHzのステレオで、LOOPSTARTとLOOPENDはサンプル単位です。Godotで使う場合は Loop を有効にし、Loop Offset に表の秒数を指定します。より細かい値は [album.json](album.json) の godot.loopOffsetSeconds に記録しています。ゲームの再生設定とAPKは変更していません。

[前の警戒版](https://shejklgaia-png.github.io/Create_Tool/music/?group=hub&mix=watch)　・　[通常版](https://shejklgaia-png.github.io/Create_Tool/music/?group=hub&mix=original)
