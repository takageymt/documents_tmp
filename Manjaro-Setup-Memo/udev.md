# udev
---
FTDI製のUSBシリアル変換器への書き込みを、ユーザ権限でも可能にする。方法は2種類あるのでそれぞれ紹介する。

## 方法1. ユーザを `uupc` グループに追加する
デバイスファイルの属性を調べてみると、所有者は `root` 、所有グループは `uupc` となっていて、権限は `0660` になっている。
```
[takage@lilienne ~]$ ls -lh /dev/ttyUSB0
crw-rw---- 1 root uucp 188, 0  9月 18 22:27 /dev/ttyUSB0

```

よって、単純にこのUSB機器を使用したいユーザを `uupc` グループに追加すれば良い。
```
gpasswd -a $USER uupc
```

## 方法2. 権限を `0666` にする
対象のUSB機器を接続した状態で `lsusb` を実行し、対象の vendor id を調べる。FTDIの場合、0403になる。
```
[takage@lilienne ~]$ lsusb
Bus 002 Device 001: ID 1d6b:0003 Linux Foundation 3.0 root hub
Bus 001 Device 006: ID 138a:0017 Validity Sensors, Inc. VFS 5011 fingerprint sensor
Bus 001 Device 005: ID 04f2:b596 Chicony Electronics Co., Ltd Integrated Camera
Bus 001 Device 009: ID 0403:6001 Future Technology Devices International, Ltd FT232 Serial (UART) IC
Bus 001 Device 003: ID 046d:c52b Logitech, Inc. Unifying Receiver
Bus 001 Device 002: ID 04fe:0020 PFU, Ltd HHKB-Classic
Bus 001 Device 001: ID 1d6b:0002 Linux Foundation 2.0 root hub
```
次に、以下の内容でルールファイルを作成する。
```
[takage@lilienne ~]$ cat /etc/udev/rules.d/99-ftid-ft232r.rules
ATTRS{idVendor}=="0403", ENV{ID_MM_DEVICE_IGNORE}="1"
SUBSYSTEM=="usb", ATTRS{idVendor}=="0403", MODE="0666"
SUBSYSTEM=="tty", ATTRS{idVendor}=="0403", MODE="0666"
```
最後に、`udevadm` コマンドを使ってルールをリロードする。
```
sudo udevadm control --reload-rules
```

USB機器を接続し直すと、権限が `0666` になっている。
```
[takage@lilienne ~]$ ls -lh /dev/ttyUSB0
crw-rw-rw- 1 root uucp 188, 0  9月 18 22:27 /dev/ttyUSB0
```

<https://gihyo.jp/admin/serial/01/ubuntu-recipe/0555?page=3>
<https://smdn.jp/electronics/udev_create_persistent_usb_device_symlink/>
<https://notchained.hatenablog.com/entry/2019/11/29/221306>
