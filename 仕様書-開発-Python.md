- [画像形式](#画像形式)
- [スクリプト仕様](#スクリプト仕様)
  - [`train_face.py`](#学習用データの追加)
  - [`predict_face.py`](#顔画像の推測)

---

## 画像形式
学習や推測に使用する画像は以下に従う事  
  - 画像サイズ: 64x64x3 (横:64px, 縦:64px, RGB)
  - 形式: jpeg (.jpg)

## スクリプト仕様
### 画像データの分離
**`split_images.py <input-dir> <output-train-dir> <output-test-dir>`**

##### 概要
指定されたディレクトリ内の画像データを、学習用ディレクトリとテスト用ディレクトリに分離する。

##### 引数リスト
input-dir: 入力ディレクトリ  
output-train-dir: 学習用ディレクトリ  
output-test-dir: テスト用ディレクトリ  

##### オプション引数
-r, --test-rate: テスト用に分離するデータの割合 (デフォルト値: 0.2)  

##### 使用例
```bash
python split_images.py -r 0.25 './face_images/' './temp_images/' './test_images/'
```

##### 注意点
出力先ディレクトリが空でない場合、ファイルが全て削除される。

### 画像データの水増し
**`generate_scratch_images.py <input-dir> <output-dir>`**

##### 概要
入力元ディレクトリ内の画像データを使用し、出力先ディレクトリに学習用の水増し画像データを生成する。

##### 引数リスト
input-dir: 入力元ディレクトリ  
output-dir: 出力先ディレクトリ  

##### 使用例
```bash
python generate_scratch_images.py './temp_images/' './train_images/'
```

##### 注意点
出力先ディレクトリ内が空でない場合、ファイルが全て削除される。

### 学習用データの追加 (WIP)
**`train_face.py <label> <img-dir>`**  

##### 概要
指定されたディレクトリの画像データを使用し、指定ラベルで学習を行う。

##### 引数リスト
label: 学習先ラベル  
img-dir: 画像データのディレクトリ  

##### 使用例
```bash
python train_face.py 12 './faces_012/'
```

##### 注意点
既に学習に使用したものと同じラベルを入力しないこと。
  