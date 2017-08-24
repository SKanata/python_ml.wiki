# 文字抽出スクリプトメモ

## 処理手順
* 学習済みのSVM モデルをロード
    * 別途学習しておく
* 学習済みの主成分分析結果をロード
    * 別途学習しておく
* 学習時に用いた標準化をロード
* opencv で画像入力
* 文字領域抽出
* 抽出した文字領域について以下の処理を施す
    * 元画像から抽出領域をトリミング
    * サイズを 300x40 に変換
    * 3次元配列(縦、横、BGR)を 1次元配列に変換
    * 次元圧縮(主成分分析)
    * 標準化
    * SVM で抽出対象領域かを判定
    * 判定の結果Trueであれば break
* 抽出対象領域に対してOCRを実施

## SVM の学習
* train データ(png)をoutputディレクトリに用意しておく
    * train データは領域抽出した画像
    * 領域抽出画像については別途用意しておく(c++)
* 正解データに正解フラグを立てる
    * 運が良いことに、ファイル名が 0020.png で終わるファイルが正解
* 全ての画像を読み込みlistに格納
    * 読み込んだ画像を 1 次元配列に変換したものを格納
* list を配列に変換 => 3 次元配列？
    * 要確認
* 学習データと検証データを分割
* 学習データを目的変数と説明変数に分離
* 学習データの説明変数を次元圧縮(pca)
    * 手動で試して見て、2次元が良さそうだったので2次元に圧縮
* 学習データの説明変数を標準化
* SVC で学習
    * 学習データを予測し、plotしておく(人が見るため)
* モデルと主成分分析と標準化の結果をpklで保存

## C++ スクリプトでの領域抽出画像作成
* ここはC++の勉強がてらC++で実装
* サンプル画像ディレクトリを用意
    * 22 枚の寿司打スクリーンキャプチャ
* サンプル画像ディレクトリのファイル一覧を取得
* ファイルそれぞれについて以下の処理を実施
    * 領域抽出
    * 抽出領域でのトリミング
    * トリミング画像の保存
        * だいたい 50〜60の画像になる
* 画像数は 1300 枚くらい
    * そのうち正解は 22 枚
    * 全画面スクリーンきゃぷちゃなので、これで十分だろう
    * 本番(ラズパイで読み込んだカメラ画像)を試すときはもう少し考えた方がよい

## 処理時間
* pkl のロード、それ以外の処理、全体の時間について計測した

        load pkl time: 0.03717803955078125
        detect time: 1.1696498394012451
        total time: 1.2068278789520264

* 全体でも1.2secしかかかっていない
* しかし、実際 python extract_characters.py すると明らかに1sec以上ゆうに経過している
* おそらくimport によるオーバーヘッドがでかい

## 参考
* [Extracting text OpenCV](https://stackoverflow.com/questions/23506105/extracting-text-opencv)
* [画像の一部のみ処理するＲＯＩの設定について](http://qiita.com/wakaba130/items/91ddc8c9d1cbf9ea8eda)
* [画像の一部切り出し](http://www.rm.is.ritsumei.ac.jp/~mori/Shohei_Mori_Site/articles/implementation/OpenCVTutorials/OpenCVTutorials.html)
* [Python3系でtesseractを使ってOCRをやってみる](http://teru0rc4.hatenablog.com/entry/2017/08/09/230046)
* [pythonを使って簡単な画像分類を実現する](http://stmind.hatenablog.com/entry/2014/01/15/012418)
* [Content-based image classification in Python](http://blog.yhat.com/posts/image-classification-in-Python.html)
* [画像フィルタリング](http://opencv.jp/opencv-2.1/cpp/image_filtering.html#Sobel)
* [その他の画像変換](http://opencv.jp/opencv-2svn/cpp/miscellaneous_image_transformations.html#cv-threshold)
* [モルフォロジー変換](http://labs.eecs.tottori-u.ac.jp/sd/Member/oyamada/OpenCV/html/py_tutorials/py_imgproc/py_morphological_ops/py_morphological_ops.html)
* [構造化要素](https://jp.mathworks.com/help/images/structuring-elements.html)
* [NumPyのarrayとPILの変換](http://d.hatena.ne.jp/white_wheels/20100322/p1)

## 現状
* 