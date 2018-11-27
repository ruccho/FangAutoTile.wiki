![](https://pbs.twimg.com/media/DrphACDU0AAyvfJ.jpg)
## Generate Settings
FangAutoTileの生成設定の項目について説明します。
以下の設定項目は「GENERATE」することで反映されます。

- Enable Padding
   - オンにすると、[テクスチャ生成](How-it-works%3F-(%E6%97%A5%E6%9C%AC%E8%AA%9E))時に各タイルの間に2pxの隙間を設けます。タイルの間に細い線が出て汚い場合にこれを有効にすると改善できる場合があります。


- Force Re-layout
   - オンにすると、[テクスチャ生成](How-it-works%3F-(%E6%97%A5%E6%9C%AC%E8%AA%9E))時にテクスチャ上のタイル位置を再計算します。何らかのトラブルでうまくタイルが生成されないときに改善できる場合があります。


- 1 Tile Per Unit
   - タイルマップ上でのタイルのサイズを指定できます。オンにしていると、入力画像の横幅が1Unitになるように自動でスケールします。シーン上でタイルマップを新規作成する際デフォルトではグリッド幅は1Unitになっているので、基本的にオンのまま変更する必要はありません。

   - グリッド幅の変更などによりタイルサイズがグリッド幅と一致していない場合は、オフにすると「Pixels Per Unit」の項目が現れるので、値を手動で調整することができます。

- Hide Aprite Assets
   - オフにすると、[テクスチャ生成](How-it-works%3F-(%E6%97%A5%E6%9C%AC%E8%AA%9E))時に一緒に生成されたSpriteのAssetをProjectウィンドウで表示します。

- Custom Maps
   - Normal MapやEmission Mapなどを使用したい場合、ここにそれらの素材をセットします。これらの素材はメインの素材と同じレイアウトで展開されFangAutoTileのAsset内に折りたたまれます。詳しくは[ここ](How-it-works%3F-(%E6%97%A5%E6%9C%AC%E8%AA%9E))に。

## Other Settings
以下の設定項目はその場で反映されます。

- Collider Type
   - Tilemap Colliderを設定した場合の挙動を設定します。「None」にすればすり抜け、「Grid」にすればグリッドめいっぱいになります。「Sprite」では画像から自動的にコライダー形状が設定されますが、現時点ではSpriteの当たり判定の詳細な設定には対応していません。

- Minimum Speed / Maximum Speed
   - アニメーション速度を設定します。それぞれのタイルにおいて、Minimum ~ Maximumの間でランダムに速度が決定されます。すべて同じ速度にする場合は同値に設定します。
   - さらにAnimation Start Timeを設定すると、アニメーションを開始する時間を設定できます。