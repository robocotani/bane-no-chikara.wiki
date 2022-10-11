### Raspberry Pi 4 (Ubuntu 20.04)にRealsense D435iを接続し、Pythonで制御するための環境構築

#### 環境
* Raspberry Pi 4 model B
* intel REALSENSE DEPTH CAMERA D435i
* Ubuntu 20.04.5
* Raspberry Pi imager v1.7.2

### Ubuntuインストール 初期設定
-Raspberry Pi imager
  -os → Other general-purpose OS →　Ubuntu → Ubuntu Server 20.04.5 LTS(64-bit)
  -ストレージ → SDカードを指定
1. Raspberry PiにSDカードを刺し、
  * キーボード
  * HDMIケーブル (HDMI1)
  * LANケーブル
  * 電源ケーブル  
　の順に接続し、起動する
2. エンターキーを押し、ログイン
　ubuntu login: ubuntu
  password: ubuntu
3. パスワードの変更
  Current password: ubuntu
  New password: "新しいパスワード"
　Retype new passwrd: "もう一度新しいパスワード"
4. キーボードレイアウト変更
  user@ubuntu:~$ sudo dpkg-reconfigure keyboard-configuration
  Generic 105-key PC (intl.)　→　Japanese → Japanese → The default for the keyboard layout → No compose key
　user@ubuntu:~$ sudo reboot
5. ネットワーク設定
　sudo /etc/netplan/99_config.yaml
　以下の内容を入力
  sudo netplan apply
  以後sshによる接続可
6. guiインストール  
`$ git clone https://github.com/IntelRealSense/librealsense.git`  
再起動
`$ sudo reboot`

### Realsense セットアップ
`$ cd librealsense/  `
`$ sudo apt install -y git libssl-dev libusb-1.0-0-dev pkg-config libgtk-3-dev  `
`$ sudo apt install -y libglfw3-dev libgl1-mesa-dev libglu1-mesa-dev  `
`$ sudo apt install -y cmake  `
`$ ./scripts/setup_udev_rules.sh  `
`$ ./scripts/patch-realsense-ubuntu-lts.sh  `
`$ mkdir build && cd build  `
`$ cmake ../  `
`$ sudo make clean && make && sudo make install`
GUIターミナルで実行
`$ realsense-viewer`
#### OpenCVインストール
環境準備
$ sudo apt update
$ sudo apt upgrade
関連ライブラリインストール
$ sudo apt install libavutil56 libcairo-gobject2 libgtk-3-0  libpango-1.0-0 libavcodec58 libcairo2 libswscale5 libtiff5 libatk1.0-0 libavformat58 libgdk-pixbuf2.0-0 libpangocairo-1.0-0 libwebp6
$ sudo apt install python3-pip
$ sudo pip install --upgrade pip
OpenCVインストール
sudo pip3 install opencv-python
インストール確認
python3

 >>> import cv2
>>> cv2.__version__

8. pyrealsense2 インストール  
`$ cd ~/librealsense/build`  
`$ cmake .. -DBUILD_PYTHON_BINDINGS=bool:true -DPYTHON_EXECUTABLE=$(which python3)`  
`$ make -j1`  
`$ export PYTHONPATH=$PYTHONPATH:/usr/local/lib`

9. サンプルプログラムの実行
プログラムの編集
/librealsense/wrappers/python/examples/opencv_viewer_example.py 
8行目
import pyrealsense2 as rs
を
import pyrealsense2.pyrealsense2 as rs
に
`$ python3 ~/librealsense/wrappers/python/examples/opencv_viewer_example.py`