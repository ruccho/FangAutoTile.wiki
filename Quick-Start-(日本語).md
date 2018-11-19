# Quick Start
![](https://pbs.twimg.com/media/DrphACUUcAIn00J.jpg)
## About
FangAutoTileを使うと、Unity標準のタイルマップシステムにおいて、オートタイル（隣接タイルの自動接続）機能をより簡単に利用できます。
ここで使用できる素材の形式は、WOLF RPGエディター(ウディタ)で利用できるオートタイル素材形式と同等のものであり、完全に互換性があります。Webで公開されているウディタ用のオートタイル素材を使用することも可能です。（ウディタ以外のソフトでの素材利用の許諾については各自で確認してください)

## 1.素材の準備

素材形式については[ウディタの公式サイト](https://www.silversecond.com/WolfRPGEditor/Guide/MAKEMAT_004.html)に詳しく掲載されています。

必要なタイル画像は全部で5パターンで、それらを縦に並べます。アニメーションさせる場合はフレーム数だけ横に素材を並べます。

![アセットの例](https://github.com/ruccho/FangAutoTile/wiki/images/terrainbase_ani_4.png) →
![アセットの例](https://github.com/ruccho/FangAutoTile/wiki/images/terrainbase_ani_4.gif)

したがって最終的な画像サイズは

- 縦: タイルサイズ x 5

- 横: タイルサイズ x フレーム数

となります。なおタイルサイズは偶数である必要があるので注意してください。

## 2.インポートとセットアップ
![](https://pbs.twimg.com/media/DrphACDU0AAyvfJ.jpg)
- 出来上がったオートタイル素材をUnityにインポートします。

    + Import Settingsでは、Advanced > Read/Write Enabled にチェックを入れます。

- Projectウィンドウ内から、右クリック > Create > FangAuto Tile して、FangAutoTileのアセットを作成します。

- 作成したアセットのInspectorを開いて、Main Textureの欄にオートタイル素材を突っ込み、「GENERATE」ボタンを押します。

    + 正常に読み込めていれば、アセットのサムネイルがタイルのものになるはずです。エラーが出たら素材が規格通りに作成されているか確認してください。

- あとは通常のタイルと同じく、パレットにFangAutoTileのアセットをドラッグ&ドロップし、Tilemapで使用することができます。

## 3.トラブルシューティング
- アニメーション速度を変えたい
    + FangAutoTileの設定で、「Minimum Speed」「Maximum Speed」「Animation Start Time」を調整してください。アニメーション速度の単位は「フレーム毎秒」で、Minimum ~ Maximumからランダムで速度が決定されます。一定速度にする場合はMinimun / Maximumを同値に設定します。

- タイルの境界に細い線が出て汚い
    + FangAutoTileの設定で、「Enable Padding」にチェックを入れ再度「GENERATE」してください。

- タイル間に隙間ができてしまう / タイルがグリッドからはみ出る
    + デフォルトでは1タイルにつき1Unit(Unity内で使用されている距離単位)を占有するようになっています。FangAutoTileの設定で「1 Tile Per Unit」のチェックを外し、Pixels Per Unitを調整して「GENERATE」してください。

- 突然タイルが消えてしまった
    + シーンを再度ロードしてください。

- タイルが使用しているテクスチャを参照したい
    + 展開済みのテクスチャのアセットはFangAutoTileのアセットの子階層に入りますのでそちらをお使いください。

- ノーマルマップやエミッションマップなどのテクスチャを使用したい
    + FangAutoTileの設定で「Custom Maps」内に使用したいテクスチャをセットして「GENERATE」すると、アセットの子階層に展開されたテクスチャのアセットが配置されます。これはメインテクスチャと同じルール/配置で展開されます。