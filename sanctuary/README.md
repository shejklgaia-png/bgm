# SERA / SANCTUARY　拠点曲・再構成版

[9曲を試聴](https://shejklgaia-png.github.io/Create_Tool/music/?group=hub&mix=sanctuary)　・　[「風の通る拠点」と聴き比べる](https://shejklgaia-png.github.io/Create_Tool/music/?group=hub&mix=pair)　・　[音源とループ位置の一覧](album.json)

初期拠点、BASE、NEXUSに各3曲。合計 15:45。セラとクレートが作業しながら外の気配をうかがう時間を、軽い刻みと明るい和音で描きました。

## 現行曲から引き継いだ音

- [BASEの設定](https://github.com/shejklgaia-png/-/blob/5031c49093ecdffc06dc40ebc4a4e5e4a24e4e96/scripts/base_exploration.gd)と[音源](https://github.com/shejklgaia-png/-/blob/5031c49093ecdffc06dc40ebc4a4e5e4a24e4e96/BGM/scrap_sanctuary_seamless.ogg)　約0.172秒の刻みを16個で一区切りとし、87 BPMの4拍子として数えました。倍の速さで数えると174 BPMです。原曲では約22秒に低音が入り、約44秒から高い金属音が目立ちます。「クレートの朝仕事」は、シ♭ → ミ♭ → ファ → シ♭ ｜ レ♭ → ミ♭ → ファ → シ♭の低音を引き継ぎます。
- [NEXUSの設定](https://github.com/shejklgaia-png/-/blob/5031c49093ecdffc06dc40ebc4a4e5e4a24e4e96/scripts/command_nexus.gd)と[音源](https://github.com/shejklgaia-png/-/blob/5031c49093ecdffc06dc40ebc4a4e5e4a24e4e96/BGM/nexus_mecha_sanctuary_seamless.ogg)　約0.167秒の刻みで、90 BPMまたは180 BPMとして数えられます。原曲の約21秒でファが約87 Hzから約44 Hzに下がり、約53秒で上に戻ります。「検査リングの青」もこの変化を中心に、ファ・ラ・ドの響きを残しました。
- 初期拠点　BASEの跳ねる刻みとNEXUSの明るい和音を合わせています。金属鍵盤の受け答えや休符で、二人の距離感を出しました。

現行のゲーム音源から短い鍵盤の音、打音、和音の余韻を切り出し、音色素材として使いました。Soundで作った金属鍵盤、エレピ、シンセの単音を加え、9曲の旋律と伴奏を新たに組み立てました。音高と拍の数値は音源の周波数・打音の間隔から推定しています。

## [初期拠点](https://shejklgaia-png.github.io/Create_Tool/music/?hub=starter&mix=sanctuary)

| 曲名・MP3 | 時間 | BPM | ゲーム用 | ループ開始 |
|---|---:|---:|---|---:|
| [トタン屋根の夜](starter/starter-01.mp3) | 1:49 | 176 | [OGG](godot/starter/starter-01.ogg) | 21.818188 秒 |
| [ふたりぶんの工具](starter/starter-02.mp3) | 1:39 | 174 | [OGG](godot/starter/starter-02.ogg) | 11.034479 秒 |
| [灯りを消さずに](starter/starter-03.mp3) | 1:47 | 180 | [OGG](godot/starter/starter-03.ogg) | 21.333333 秒 |

- **トタン屋根の夜**　屋根を打つ細かな雨に、金属の鍵盤が短く返事をします。作業場の刻みに、格納庫で聞こえるファの和音がのぞきます。
- **ふたりぶんの工具**　二人が交互に工具を渡すように、丸い打音と短いエレピの旋律を左右に振りました。裏拍の返事が少しずつ変わります。
- **灯りを消さずに**　夜明け間近のガレージ。薄く伸びる和音に、ファからドへ上がる小さな合図を重ねました。後半で高い音が追い付きます。

## [BASE](https://shejklgaia-png.github.io/Create_Tool/music/?hub=base&mix=sanctuary)

| 曲名・MP3 | 時間 | BPM | ゲーム用 | ループ開始 |
|---|---:|---:|---|---:|
| [クレートの朝仕事](base/base-01.mp3) | 2:12 | 174 | [OGG](godot/base/base-01.ogg) | 22.068958 秒 |
| [炉のそばで](base/base-02.mp3) | 1:50 | 174 | [OGG](godot/base/base-02.ogg) | 22.068958 秒 |
| [三本の作業腕](base/base-03.mp3) | 1:39 | 174 | [OGG](godot/base/base-03.ogg) | 11.034479 秒 |

- **クレートの朝仕事**　現行BASEの8小節の低音進行と弾む刻みを軸に、短い鍵盤の呼びかけを加えました。朝の点検が進むにつれて音が増えます。
- **炉のそばで**　炉が温まるようにエレピの和音を長く残し、裏拍にだけ金属の音を置きました。中盤では短い高音の応答を挟みます。
- **三本の作業腕**　3つずつ区切ったフレーズを左右から重ねます。作業腕がふと止まる一拍を挟んで、低音と打音が一緒に動き出します。

## [NEXUS](https://shejklgaia-png.github.io/Create_Tool/music/?hub=nexus&mix=sanctuary)

| 曲名・MP3 | 時間 | BPM | ゲーム用 | ループ開始 |
|---|---:|---:|---|---:|
| [検査リングの青](nexus/nexus-01.mp3) | 1:25 | 180 | [OGG](godot/nexus/nexus-01.ogg) | 21.333333 秒 |
| [換装シーケンス](nexus/nexus-02.mp3) | 1:36 | 180 | [OGG](godot/nexus/nexus-02.ogg) | 10.666667 秒 |
| [ゲートが開く前に](nexus/nexus-03.mp3) | 1:47 | 180 | [OGG](godot/nexus/nexus-03.ogg) | 21.333333 秒 |

- **検査リングの青**　高いファとラが輪を描き、低いファが1オクターブ下に切り替わります。検査が一巡すると高音の刻みだけが一度消えます。
- **換装シーケンス**　固定ピンのような二連打に、短い電子音が順番にかみ合います。シ♭からラに戻る音で緊張をほどきます。
- **ゲートが開く前に**　出撃を待つ二人の合図を、離れた音域の鍵盤で交わします。高音が一度引いたあと、明るいファの和音に戻ります。

## 再生設定

試聴用MP3は最後にフェードします。Godot用OGGはイントロを一度だけ再生し、曲末から指定位置に戻る構成です。48 kHzのステレオで、LOOPSTARTとLOOPENDはサンプル単位です。Godotで使う場合は Loop を有効にし、Loop Offset に表の秒数を指定します。より細かい値は [album.json](album.json) の godot.loopOffsetSeconds に記録しています。ゲームの再生設定とAPKは変更していません。

[前の警戒版](https://shejklgaia-png.github.io/Create_Tool/music/?group=hub&mix=watch)　・　[通常版](https://shejklgaia-png.github.io/Create_Tool/music/?group=hub&mix=original)
