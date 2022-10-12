# Raspberry Pi 4 (Ubuntu 20.04)にRealsense D435iを接続し、Pythonで制御  
pyrealsense2ライブラリを使用したサンプルプログラムの実行まで

## 環境
* Raspberry Pi 4 model B
* intel REALSENSE DEPTH CAMERA D435i
* Ubuntu 20.04.5
* Raspberry Pi imager v1.7.2

## Ubuntuインストール 初期設定
### Raspberry Pi imager
os → Other general-purpose OS →　Ubuntu → Ubuntu Server 20.04.5 LTS(64-bit)  
ストレージ → SDカードを指定
### 起動  
Raspberry PiにSDカードを刺し、
  * キーボード
  * HDMIケーブル (HDMI1)
  * LANケーブル
  * realsense  
  
を接続し、起動する  
ログインへ移るために1度Enterキーを押す
#### ログイン
```
ubuntu login: ubuntu
password: ubuntu
```
#### パスワードの変更
```
Current password: ubuntu
New password: "新しいパスワード"
Retype new passwrd: "もう一度新しいパスワード"
```
#### キーボードレイアウト変更
```
user@ubuntu:~$ sudo dpkg-reconfigure keyboard-configuration
```
以下の順に選択
```
Genric 105-key PC (intl.)
Japanese
Japanese
The default for the keyboard layout
No compose key
```
#### 再起動
```
user@ubuntu:~$ sudo reboot
```
#### ネットワーク設定
新しいファイルを作成
```
$ sudo nano /etc/netplan/99_config.yaml
```
設定を記述し保存  
↓有線LANでの設定例↓
```
network:
  version: 2
  renderer: networkd
  ethernets:
    eth0:
      dhcp4: false
      dhcp6: false
      addresses: [192.168.1.70/24]
      gateway4: 192.168.1.1
      nameservers:
        addresses: [192.168.1.1]
```
#### 設定を適用
```
$ sudo netplan apply
```
以後sshによる接続可
#### GUIインストール  
```
$ sudo apt update
$ sudo apt install -y ubuntu-desktop
```
#### 再起動  
```
$ sudo reboot
```

## Realsense セットアップ
```
$ git clone https://github.com/IntelRealSense/librealsense.git
$ cd librealsense/  
$ sudo apt install -y git libssl-dev libusb-1.0-0-dev pkg-config libgtk-3-dev  
$ sudo apt install -y libglfw3-dev libgl1-mesa-dev libglu1-mesa-dev  
$ sudo apt install -y cmake  
$ ./scripts/setup_udev_rules.sh  
$ ./scripts/patch-realsense-ubuntu-lts.sh  
$ mkdir build && cd build  
$ cmake ../  
$ sudo make clean && make && sudo make install
```
GUI上ターミナルで実行  
```
$ realsense-viewer
```
ビューワーが起動することを確認


## OpenCVインストール
#### 環境準備
```
$ sudo apt update
$ sudo apt upgrade
```
#### 関連ライブラリインストール
```
$ sudo apt install libavutil56 libcairo-gobject2 libgtk-3-0  libpango-1.0-0 libavcodec58 libcairo2 libswscale5 libtiff5 libatk1.0-0 libavformat58 libgdk-pixbuf2.0-0 libpangocairo-1.0-0 libwebp6
$ sudo apt install python3-pip
$ sudo pip install --upgrade pip
```
#### OpenCVインストール  
`$ sudo pip3 install opencv-python`  
#### インストール確認  
```
$ python3

>>> import cv2
>>> cv2.__version__

>>> exit() #python3終了
```
OpenCVのバージョンが表示されることを確認

## pyrealsense2 インストール  
```
$ cd ~/librealsense/build  
$ cmake .. -DBUILD_PYTHON_BINDINGS=bool:true -DPYTHON_EXECUTABLE=$(which python3)  
$ make -j1  
$ export PYTHONPATH=$PYTHONPATH:/usr/local/lib
```

## サンプルプログラムの実行
#### プログラムの編集
```
$ nano /librealsense/wrappers/python/examples/opencv_viewer_example.py 
```
8行目
```
変更前： import pyrealsense2 as rs
変更後： import pyrealsense2.pyrealsense2 as rs
```

#### サンプルプログラム実行
```
$ python3 ~/librealsense/wrappers/python/examples/opencv_viewer_example.py
```

### 参考文献
* Raspberry Pi 4にUbuntu ROS Realsenseセットアップ  
  [[https://zenn.dev/karaage0703/articles/808d3922a1671b]]
* Raspberry PiにUbuntu 20.04をインストール  
  [[https://zenn.dev/karaage0703/articles/d99d874ff750d8]]
* Ubuntuキーボードレイアウト変更  
  [[https://geek-memo.com/ubukey/]]
* Ubuntu 20.04 LTSで固定IPアドレスの設定 - Qiita  
  [[https://qiita.com/zen3/items/757f96cbe522a9ad397d]]
* Ubuntuにpip/pip3をインストールする – Pythonプログラミング物語  
  [[https://pcl.solima.net/pyblog/archives/57]]
* 【Raspberry Pi】opencvをインストールする方法  
  [[https://raku-tech.com/rasberrypi/opencv-install/]]
* librealsense/installation_raspbian.md at master · IntelRealSense/librealsense  
  [[https://github.com/IntelRealSense/librealsense/blob/master/doc/installation_raspbian.md]]
* #EP7 Intel RealSense D435 With Raspberry pi 4 (Python3.7.3) - YouTube  
  [[https://www.youtube.com/watch?v=8UUkDBBURZo]]