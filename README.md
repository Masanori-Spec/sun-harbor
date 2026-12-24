# SunHarbor｜影の指定を守る共通照明リハーサル

[配布ZIPをダウンロード](./SunHarbor-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


English（配布ZIP内: `README.en.md`） · 実描画比較PDF（配布ZIP内: `examples/native-proof.pdf`） · 4カットの照明票（配布ZIP内: `examples/stage-result/review.html`） · 方式と検証（配布ZIP内: `METHODS.md`） · [MIT](LICENSE)

舞台小物の配置がカットごとに変わっても、床上の文字や目印に影を落としたくない場所、一方で影が欲しい場所があります。SunHarborは作者が指定する箱形の小物、床セル中心の明暗条件、有限のSun方向候補から、各カットの条件をすべて満たす照明設定を選び、**方向の種類数、次いで隣接カットの切替回数を最少化**します。小物の形状は変更しません。

## 合成見本

ZIPを展開してPDFかHTMLを開いてください。4カットの例は東→東→西→西、2種類、1切替、作者の優先指定から2変更。特定の方向だけ有効なカットがあるため1種類では成立しません。各カットに適合する全候補と違反マスの根拠も記録します。

- 4カットのBlender実シーン（配布ZIP内: `examples/stage-native/lighting.blend`）
- 斜め光・浮いた屋根の見本（配布ZIP内: `examples/diagonal-result/review.html`） / Blender実シーン（配布ZIP内: `examples/diagonal-native/lighting.blend`）
- 両側に影を求める矛盾（配布ZIP内: `examples/blocked-result/review.html`）
- 箱の角をかすめる光線（配布ZIP内: `examples/grazing-result/review.html`）：境界接触は保留、明暗のどちらにも合格扱いしない

## 自分の舞台例

Python 3.10＋、標準ライブラリのみ。新規出力先を指定。

```sh
python3 sun_harbor.py examples/stage.json my_review
```

- size: 床格子の幅、高さ（2～16マス）。原点左下、x右、y上。
- directions: 1～8方向。id、dx、dy（床から太陽方向へzを1進む際の水平変位、絶対値4以下）、cost（0～1000）。
- shots: 1～12カット、順序付き。id、boxes（各0～20箱、[xmin,ymin,zmin,xmax,ymax,zmax]、zは0～16）、marks（[x,y,litまたはshadow]、0始まり、床セル中心）、preferred、allowed（許可方向のIDリスト）。座標は整数または有理数文字列 "1/2" のみ。
- 目的順：使用方向数、切替回数、優先からの変更数、入力費用合計、辞書順。候補内の最適値です。

report.json、review.svg、review.htmlが出力されます。違反時は各方向の根拠セル、影/境界接触の場合に箱番号と交差パラメータを提示します。終了コード0＝成立、2＝あるカットが不成立、1＝入力/処理エラー。実アプリの自動生成例はtests/check_blender.py。

## 検証・制限

独立の投影凸包オラクル320場面、10,240光線（内410かすめ）、全探索割当オラクル320ジョブ、3,323割当。5試験。Blender 4.3.2の角度0のSun実影描画5枚、312判定確定画素で全一致、8境界接触画素は除外。確定明部最小230、影最大0（8bit RGB最大値）。保存した実シーンの再開封でも検証。証拠PDFは実際の描画画像を使用。

不透明な軸平行箱、床z=0、平行光線1方向、ハードな直接影、指定セル中心だけの簡易設計です。柔らかい影・GI・反射・拡散光・照明露出・任意メッシュ・連続した全領域の可視性・物理的な安全・他エンジン結果は保証しません。Blenderで影だけを確認するため箱のカメラ可視性はオフ（影はオン）。実際の撮影環境や完成画の美しさを自動判定するものではありません。
