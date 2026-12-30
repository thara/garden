# ゲーム開発: Color Picking / ID Buffer

## Color Picking と ID Buffer とは

ゲーム開発における **Color Picking（カラーピッキング）** と **ID Buffer（IDバッファ）** は、画面上のマウスカーソルやタップ位置にある 3D オブジェクトや UI パーツを高速・正確に特定するための定番の描画手法。

通常の「レイキャスト（光線とコライダーの当たり判定）」とは異なり、GPU のレンダリングパイプラインを利用して「見たままの形状」で判定できるのが最大の特徴。

### 基本的な仕組み

1. **オフスクリーン描画（ID バッファの作成）**
   画面には表示されないフレームバッファ（レンダーテクスチャ）を用意し、対象オブジェクトを「ライティングやテクスチャなし」で描画する。
2. **ID を色（または整数値）にエンコード**
   各オブジェクトに割り当てた一意の番号（ID = 1, 2, 3...）を、RGB カラーや整数バッファの値として出力する（0 は背景・未選択用として空けておくのが一般的）。
3. **ピクセルの読み取りと復元**
   クリックされた座標 (x, y) の 1 ピクセルだけを CPU 側へ読み出し（例：OpenGL の `glReadPixels` など）、色から元のオブジェクト ID へデコードして対象を特定する。

### レイキャストとの比較

| 比較項目 | Color Picking (ID Buffer) | レイキャスト (Physics / Math) |
|---|---|---|
| 判定精度 | ピクセル単位で完全一致（頂点アニメーションやシェーダー変形にも対応） | コライダー（当たり判定用メッシュ）の形状に依存 |
| 実装コスト | 専用パスやレンダーターゲットの構築が必要 | エンジンの標準機能で簡単に実装可能 |
| パフォーマンス | GPU 描画負荷＋CPU-GPU 間の読み出し待機（ストール）に注意が必要 | オブジェクト数やポリゴン数が少なければ非常に高速 |
| 主な用途 | ゲームエディタのギズモ操作、RTS の大量ユニット選択、複雑な変形メッシュ | FPS の射撃判定、一般的なアクションゲームのクリック移動 |

### 実装時の重要な注意点

- **アンチエイリアス（MSAA など）を無効にする**
  ID バッファの描画時にアンチエイリアスがかかると、オブジェクトの境界線で隣り合う ID の色が混ざり、全く別のオブジェクト ID に化けるバグが発生する。テクスチャの補間も必ず Nearest / Point に設定する。
- **カラーフォーマットとビット深度**
  RGBA8（各色 8bit）に ID を詰め込む場合、`R + (G << 8) + (B << 16)` の計算で約 1,677 万個の ID を扱える。現代のグラフィックス API であれば、色変換の誤差を防ぐため `R32_UINT` などの整数テクスチャフォーマットを直接使うのが主流。
- **非同期読み出し（PBO / Readback）の活用**
  毎フレーム同期的にピクセルを読み出すと、GPU の処理完了を CPU が待つことになりフレームレートが低下する。マウスクリック時のみ実行するか、1〜2 フレーム遅延させて非同期で読み出す設計が推奨される。

### 解説ページ（Color Picking / ID Buffer）

**基礎からコードまで学べる定番チュートリアル（英語）**

- [OpenGL-Tutorial.org - Picking with an OpenGL hack](https://www.opengl-tutorial.org/miscellaneous/clicking-on-objects/picking-with-an-opengl-hack/) - 最も有名な入門解説の 1 つ。オブジェクト ID を RGB 値にエンコードする方法から、`glReadPixels` で読み取って元の ID に戻す具体的なコード、さらに同期読み出しによるパフォーマンス低下（ストール）の注意点まで解説。
- [MB Softworks - Framebuffer 3D Color Picking](https://www.mbsoftworks.sk/tutorials/opengl4/028-framebuffer-3D-color-picking/) - モダンな OpenGL 4 をベースに、オフスクリーン用のフレームバッファオブジェクト（FBO）を構築して 3D オブジェクトのピッキングを行う手順をステップバイステップで解説。
- [Lighthouse3D - OpenGL Selection Tutorial](https://www.lighthouse3d.com/tutorials/opengl-selection-tutorial/) - 背景を黒（0）にし、各オブジェクトに固有の色コードを割り当ててバックバッファから判定する基本的なアルゴリズムと、`glReadPixels` のパラメータ仕様を丁寧に解説した古典的リファレンス。

**WebGL / モダンな実装・応用例の解説（英語）**

- [Sparrow WebGL Devlog 7: Pixel Perfect 3D Object Selection](https://pingpoli.de/sparrow-7-color-picking) - WebGL 環境におけるピクセル単位の 3D オブジェクト選択（Color Picking）の実装プロセスをまとめた開発ログ。
- [Khronos Forums - Accurate Colour Picking](https://community.khronos.org/t/accurate-colour-picking/106554) - ボトルネックになりやすい `glReadPixels` による CPU-GPU 間のパイプラインストールを、`GL_PIXEL_PACK_BUFFER`（PBO）や `glFenceSync` を使って非同期処理で回避する実践的なテクニックの議論。

**検索のコツ**

日本語では「カラーピッキング」が UI の「スポイトツール（色取得）」の意味で使われることが多いため、検索する際は **「GPU Picking」「ID Buffer」「オフスクリーンレンダリング ピッキング」** などのキーワードで調べると技術記事が見つかりやすい。

---

## Hit Mask で使う手法

**Hit Mask（ヒットマスク）** とは、主に 2D ゲーム、UI、アドベンチャーゲームの背景クリック判定（ポイント＆クリック）などで使われる、「判定専用の画像（マスクテクスチャ）を用意し、クリック座標のピクセルの色（または値）を読み取って当たり判定を行う手法」。

ID Buffer が「毎フレーム GPU で動的に描画して作る」のに対し、Hit Mask は「あらかじめ画像データ（PNG など）やメモリ上の配列として静的に用意しておく」のが最大の特徴。

### Hit Mask の基本的な仕組み

1. **表示用画像とマスク画像のペアを用意**
   画面に表示するイラストや UI 画像と、まったく同じ解像度の「色分けされた判定用画像（Hit Mask）」を 1 枚用意する。
2. **部位・オブジェクトごとに色を塗る**
   マスク画像上で、クリックさせたい領域ごとに一意の色を塗る（例：背景＝黒 `#000000`、ドア＝赤 `#FF0000`、宝箱＝青 `#0000FF`、またはグレースケールで ID=1, 2, 3...）。
3. **クリック座標のピクセルを参照**
   ユーザーが画面をクリックしたら、その座標 (x, y) を画像のローカル座標に変換し、マスク画像データの該当ピクセルの色（RGBA 値）を取得してどのオブジェクトが押されたかを判定する。

### ID Buffer との違い・使い分け

| 比較項目 | Hit Mask（ヒットマスク） | ID Buffer（GPU Color Picking） |
|---|---|---|
| データの作り方 | ペイントソフト等で事前に画像として作成 | 実行時に GPU で毎フレーム描画して生成 |
| 判定処理の主体 | CPU（メモリ上のピクセル配列を直接参照） | GPU（オフスクリーン描画＋Readback） |
| 得意な対象 | 2D イラスト、複雑な形の UI ボタン、世界地図の領土選択 | 動く 3D オブジェクト、大量のユニット、アニメーションするメッシュ |
| メリット | 実行時の描画負荷がほぼゼロ、ストールが起きない | カメラが動いたりオブジェクトが変形しても自動追従する |

### 実装時のよくある工夫・注意点

- **GPU テクスチャではなく CPU メモリに保持する**
  GPU のテクスチャとして読み込むと、ピクセルの色を調べる際に GPU からの読み出し待機（ストール）が発生する。そのため、C# の `Color[]` や JavaScript の `ImageData` など、CPU 側の配列データとして保持しておくのが定石。
- **圧縮フォーマット（JPEG や DXT/BC 圧縮）を使わない**
  非可逆圧縮を使うと色の境界が滲んだり微妙に数値が変わったりして、別の ID として誤判定される。必ず **PNG（無圧縮・可逆圧縮）** や生のビットマップを使用し、アンチエイリアスなしで描画・書き出しを行う。
- **エンジン標準機能の活用**
  - **Unity**: `Texture2D.GetPixel()` を使うほか、UI（`Image` コンポーネント）であれば標準の `Image.alphaHitTestMinimumThreshold` を使うと、画像のアルファ値（透明度）をそのまま簡易的な Hit Mask として利用できる。
  - **Web / HTML5 Canvas**: 画面外の `<canvas>` にマスク画像を描画し、`ctx.getImageData(x, y, 1, 1)` で 1 ピクセルの色を取得するのが定番。

### 解説ページ（Hit Mask）

**Web / HTML5 Canvas（色分けされたヒットキャンバスを使う定番手法）**

- [Hit Region Detection For HTML5 Canvas And How To Listen To Click Events On Canvas Shapes](https://medium.com/@lavrton/hit-region-detection-for-html5-canvas-and-how-to-listen-to-click-events-on-canvas-shapes-815034d7e9f8) - 表示用のキャンバスとは別に非表示のヒット検出用キャンバス（Hit Canvas）を用意し、図形ごとに一意の RGB カラーを割り当てて `getImageData()` でクリック位置の色を判定する「カラーキー方式」の解説記事。
- [Konva.js - HTML5 Canvas Custom Hit Detection Function Tutorial](https://konvajs.org/docs/events/Custom_Hit_Region.html) - 上記記事の筆者が開発した 2D キャンバスライブラリの公式ドキュメント。見た目とは異なる当たり判定領域（Hit Region）をカスタム描画して判定させる仕組みやメリットを解説。

**Unity（ピクセル単位の UI クリック判定）**

- [Unity 公式スクリプトリファレンス - UI.Image.alphaHitTestMinimumThreshold](https://docs.unity3d.com/ja/2018.4/ScriptReference/UI.Image-alphaHitTestMinimumThreshold.html) - 画像のアルファ値（透明度）を簡易的なヒットマスクとして使い、透明部分をくり抜いてクリック判定を行う標準機能の公式リファレンス（Read/Write Enabled の有効化などの制約も記載）。
- [Qiita - SpriteのPhysics Shapeを使ってuGUIで自由な形の当たり判定を作る](https://qiita.com/sune2/items/cf9ef9d197b47b2d7a10) - `alphaHitTestMinimumThreshold` によるピクセル参照の仕組みと、メモリ消費・スプライトアトラス非対応といった弱点、および代替アプローチを日本語で詳しく解説。

**Godot Engine（白黒ビットマップによる Click Mask）**

- [Godot Engine 公式ドキュメント - TextureButton(texture_click_mask)](https://docs.godotengine.org/ja/4.x/classes/class_texturebutton.html#class-texturebutton-property-texture-click-mask) - 白黒の `BitMap` リソースを `TextureButton` に割り当て、白いピクセル部分のみをクリック可能にする標準機能のドキュメント。
- [【Godot4】TextureButtonの透明部分をクリック判定から除外する方法](https://the-unmaintainables.com/10024/) - マスク用の PNG 画像を `BitMap` 形式でインポートし、ボタンのクリック判定領域として設定するまでの具体的な手順を画像付きで解説した日本語記事。

**検索のコツ**

この手法は分野によって名称が分かれるため、実装したい環境に合わせて **「Hit Region Detection（Web系）」「Click Mask / BitMap Mask（2Dゲームエンジン系）」「Province Map Color Picking（戦略ゲームの地図判定など）」** といったキーワードで検索すると目的に合った実装例が見つかりやすい。

---

## この手法を誰が発見した？ 手法そのものの解説ページは？

「ID Buffer（別バッファにオブジェクトの識別番号を書き込んで判定する手法）」の学術的な起源として最も広く引用されているのは、1984 年に **ハンク・ウェグホースト（Hank Weghorst）** らが発表した論文。

一方、Color Picking や Hit Mask といった「ピクセルの色やビットマップの値をそのまま当たり判定のインデックスとして使う発想」そのものは、特定の 1 人の発明ではなく、1960 年代〜1980 年代の GUI・フレームバッファの黎明期に自然発生的に確立されたエンジニアリングの定石（フォークロア的技法）。

### 1. 学術的なルーツと発見者（ID Buffer / Item Buffer）

- **提唱者**: Hank Weghorst, Gary Hooper, Donald P. Greenberg（コーネル大学）
- **論文（1984年）**: [Improved Computational Methods for Ray Tracing](https://dl.acm.org/doi/pdf/10.1145/357332.357335)（ACM Transactions on Graphics 掲載）
- **内容（Item Buffer の発明）**:
  当時計算コストが非常に高かったレイトレーシングを高速化するため、前処理として Z バッファ法を使い、「色ではなく、そのピクセルに見えているオブジェクトの識別番号（インデックス）を格納したバッファ」を生成する手法を発表し、これを **Item Buffer（アイテムバッファ）** と名付けた。
  現在ゲーム開発で「ID Buffer」「Visibility Buffer」「Object ID Pass」と呼ばれている手法の直接の理論的ルーツは、この Item Buffer にある。

### 2. Color Picking と Hit Mask の歴史的経緯

特定の論文や特許による「発明」ではなく、ハードウェアと GUI の進化とともに自然発生したため、単一の発見者は存在しない。

- **Hit Mask（ビットマップ・マスク判定）のルーツ: 1960年代〜1980年代初頭**
  1963 年の Ivan Sutherland による Sketchpad（世界初の GUI）以降、1970 年代の Xerox PARC や 1984 年の初代 Macintosh にかけて、「画面の座標 (x, y) に対応するメモリ上の 1 ビット（白黒マスク）やインデックス値を直接参照して、どのアイコンやウィンドウがクリックされたか判定する」手法が OS やペイントソフトの基本設計として定着した。
- **Color Picking（色による ID 代用）のルーツ: 1980年代後半〜1990年代**
  初期の 3D グラフィックス API（IRIS GL や初期の OpenGL）には、現在のような「整数専用テクスチャ（`R32_UINT`）」や柔軟な汎用バッファがなかった。そのため、開発者たちが「本来の『色』を出力する仕組み（カラーバッファ）に、無理やりオブジェクト番号を RGB 値として流し込み、`glReadPixels` で読み戻す」というハック（裏技）を編み出した。これが「Color Picking」と呼ばれる由来。

### 3. 特定のライブラリに依存しない「手法そのもの」の解説ページ

- [ACM Digital Library - Improved Computational Methods for Ray Tracing](https://dl.acm.org/doi/pdf/10.1145/357332.357335) (1984)
  ID Buffer の原型である「Item Buffer」を世界で初めて定義した原典論文（10 ページ目付近でアルゴリズムが解説されている）。
- [Filmic Worlds - Visibility Buffer Rendering with Material Graphs](https://filmicworlds.com/blog/visibility-buffer-rendering-with-material-graphs/)
  現代の 3D ゲームエンジンにおいて、ID Buffer（プリミティブ ID やインスタンス ID を書き込むバッファ）が単なるクリック判定だけでなく、最新レンダリングパイプライン（Visibility Buffer）の根幹としてどう使われているかを解説した技術記事。

---

## 「ピクセルの色やビットマップの値をそのまま当たり判定のインデックスとして使う発想」を直接解説したページ

画像データを「見た目の絵」ではなく「2 次元の数値配列・ルックアップテーブル」として扱い、座標 (x, y) の色値で判定する設計思想を直接解説している代表的なページ。

### 1. 手法の概念・仕組みを直接解説しているページ

- [Envato Tuts+ - Pixel-Level Collision Detection Based on Pixel Colors](https://code.tutsplus.com/pixel-level-collision-detection-based-on-pixel-colors--active-11277t) - 特定のエンジンに依存しないアルゴリズム解説記事。幾何学的な計算（バウンディングボックスなど）ではなく、「ビットマップのピクセル色そのものを判定データとして使い、特定の色が存在するかどうかで衝突やヒットを検出する考え方」とパフォーマンス比較を解説。
- [Red Blob Games - Pixel-based / Grid-based Map Representations](https://www.redblobgames.com/grids/hexagons/)- ゲーム開発のアルゴリズム解説で世界的に有名なサイト。マップ表現や座標変換（Coordinate systems や各種記事）では、画面上の座標を配列インデックスに変換してデータを直接参照する（ルックアップする）データ指向の考え方を体系的に解説。
- [Wikipedia - Lookup table（Image processing / Indexing）](https://en.wikipedia.org/wiki/Lookup_table#Lookup_tables_in_image_processing) - プログラミング全般における「計算の代わりに配列のインデックス参照（O(1)）で結果を得る」ルックアップテーブル（LUT）の概念解説。Hit Mask や Color Picking は「2 次元画像を空間のルックアップテーブルとして転用する」応用例にあたる。

### 2. 実務での具体的な「色分けインデックス」設計の解説

- [Reddit r/godot - How to Create a Pixel Perfect Collision Map in Godot(Country Map)](https://www.reddit.com/r/godot/comments/xza19y/how_to_create_a_pixel_perfect_collision_map_in/) - タイトルに Godot とあるが、前半の解説は完全にツール非依存の設計論。世界地図や複雑なイラストに対し、「RGB の R チャンネルの値を 1, 2, 3... と 1 ずつ増やして塗り分けた判定用画像（Collision Map）を作り、マウスの座標の R 値をそのまま配列のインデックス（ID）として読み取る」実践的なワークフローを解説。
- [YouTube - Pixel Collision Detection | Terrain Color-Based Contact Check](https://www.youtube.com/watch?v=HzUpH_1Lh5Y) - 背景画像のピクセルの色（RGB 値）をそのまま「床・壁・ダメージ床」などの属性インデックスとして読み取り、当たり判定を行う古典的かつ汎用的な手法の解説動画。

### なぜ「専用の教科書的ページ」が少ないのか？

この手法はコンピュータサイエンスの独立した専門理論ではなく、以下の 2 つの基礎概念を組み合わせた現場の知恵（デザインパターン）だから。

1. 画像は「2 次元配列（`Color[width][height]`）」に過ぎないというデータ構造の理解
2. 座標 (x, y) から配列を O(1) で引く **ルックアップテーブル（Lookup Table）** の応用

そのため、大学などの教科書では「2 次元配列のインデックス参照」として扱われ、ゲーム開発の現場では **「Color-coded Collision Map（色分け衝突マップ）」** や **「Hit Mask」** という呼び名でノウハウが共有されている。
