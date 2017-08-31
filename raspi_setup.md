# ラズパイのセットアップ

## opencv のインストール

* 参考にしたURL
    * [OpenCV + Python3 on Raspberry Pi](http://qiita.com/nanbuwks/items/422eb405ceef84826ab4)

* 下準備

        $ sudo apt-get install build-essential git cmake pkg-config libjpeg-dev libtiff5-dev libjasper-dev libpng12-dev libavcodec-dev libavformat-dev libswscale-dev libv4l-dev libgtk2.0-dev libatlas-base-dev gfortran

* ソースの取得からのビルド

        $ git clone https://github.com/Itseez/opencv.git
	$ cd opencv_contrib/
	$ git checkout 3.2.0
	$ git checkout -b 3.2.0
        $ cd ../
	$ git clone https://github.com/Itseez/opencv_contrib.git
	$ cmake -D CMAKE_BUILD_TYPE=RELEASE -D CMAKE_INSTALL_PREFIX=/usr/local -D INSTALL_PYTHON_EXAMPLES=ON -D OPENCV_EXTRA_MODULES_PATH=~/src/opencv_contrib/modules ..
	$ make -j8
	$ sudo make install
	$ sudo ldconfig


* リンク貼り付け

        $ ln -s /usr/local/lib/python3.4/dist-packages/cv2.cpython-34m.so /home/pi/.pyenv/versions/3.6.2/lib/python3.6/site-packages/cv2.so

# ほかライブラリインストール
* pyocr, numpy, pandas, scypi, sklearn

       $ sudo apt install -y libtesseract-dev libleptonica-dev tesseract-ocr
