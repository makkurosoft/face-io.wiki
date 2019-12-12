## 一覧
- [画像形式](#画像形式)
- [スクリプト仕様](#スクリプト仕様)
  - [`顔画像の取得 - record_faces.py`](#顔画像の取得)
  - [`画像データの分離 - split_images.py`](#画像データの分離)
  - [`画像データの水増し - generate_scratch_images.py`](#画像データの水増し)
  - [`学習モデルの作成 - create_model.py`](#学習モデルの作成)
  - [`学習用データの追加 - train_face.py`](#学習用データの追加)
  - [`顔画像の推測 - predict_face.py`](#顔画像の推測)

---

## 画像形式
学習や推測に使用する画像は以下に従う事  
  - 画像サイズ: 64 x 64 x 3 (RGB, 横:64px 縦:64px)
  - 形式: jpeg (.jpg)

## スクリプト仕様
### 顔画像の取得
**`record_faces.py [options...] <output-dir>`**

##### <u>概要</u>
カメラを使用して、学習に用いる顔の画像を複数枚取得する。

##### <u>引数リスト（必須）</u>
|引数|説明|型|
|---|---|:-:|
|`output-dir`|出力先ディレクトリ|str|

##### <u>オプション引数</u>
|引数|説明|型|デフォルト|
|---|---|:-:|:-:|
|`-n`, `--num-faces`|取得する顔画像データの数|int|50|

##### <u>使用例</u>
```bash
python record_faces.py -n 100 './faces_001'
```

---

### 画像データの分離
**`split_images.py [-i <input-dir>] [-or <output-train-dir>] [-ot <output-test-dir>] [options...]`**

##### <u>概要</u>
指定されたディレクトリ内の画像データを、学習用ディレクトリとテスト用ディレクトリに分離する。

##### <u>引数リスト（必須）</u>
|引数|説明|型|
|---|---|:---:|
|`-i`, `--input-dir`|入力ディレクトリ|str|
|`-or`, `--output-train-dir`|学習用ディレクトリ|str|
|`-ot`, `--output-test-dir`|テスト用ディレクトリ|str|

##### <u>オプション引数</u>
|引数|説明|型|デフォルト|
|---|---|:-:|:-:|
|`-r`, `--test-rate`|テスト用に分離するデータの割合|float|0.2|

##### <u>使用例</u>
```bash
python split_images.py -i './face_images' -or './temp_images' -ot './test_images' -r 0.25
```

##### <u>注意点</u>
出力先ディレクトリが空でない場合、ファイルが全て削除される。

---

### 画像データの水増し
**`generate_scratch_images.py [-i <input-dir>] [options...] <output-dir>`**

##### <u>概要</u>
入力ディレクトリ内の画像データを基に、学習用の水増し画像データを出力先ディレクトリへ生成する。

##### <u>引数リスト（必須）</u>
|引数|説明|型|
|---|---|:-:|
|`-i`, `--input-dir`|入力ディレクトリ|str|
|`output-dir`|出力先ディレクトリ|str|

##### <u>使用例</u>
```bash
python generate_scratch_images.py -i './temp_images' './train_images'
```

##### <u>注意点</u>
出力先ディレクトリ内が空でない場合、ファイルが全て削除される。

---

### 学習モデルの作成
**`create_model.py [-ir <input-train-dir>] [-it <input-test-dir>] [options...] <output-file>`**

##### <u>概要</u>
入力された学習データとテストデータを基に、学習モデルを作成する。

##### <u>引数リスト（必須）</u>
|引数|説明|型|
|---|---|:-:|
|`-ir`, `--input-train-dir`|学習用ディレクトリ|str|
|`-it`, `--input-test-dir`|テスト用ディレクトリ|str|
|`output-file`|出力ファイル名|str|

##### <u>オプション引数</u>
|引数|説明|型|デフォルト|必須|
|---|---|:-:|:-:|:-:|
|`-e`, `--epochs`|エポック数|int|20||
|`-s`, `--batch-size`|バッチサイズ|int|32||

##### <u>使用例</u>
```bash
python create_model.py -n 4 -e 30 './train_images' './test_images' './models/model.h5'
```

---

### 学習用データの追加
**`train_face.py <label> <image-dir>`**  

##### <u>概要</u>
指定されたディレクトリの画像データを使用し、指定ラベルで学習を行う。

##### <u>引数リスト</u>
|引数|説明|型|
|---|---|:-:|
|`label`|学習ラベル|str|
|`image-dir`|画像データのディレクトリ|str|

##### <u>使用例</u>
```bash
python train_face.py 12 './faces_012'
```

##### <u>注意点</u>
既に学習に使用したものと同じラベルを入力しないこと。
  