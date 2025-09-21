# ネットワーク関連のコマンド
---
## ネットワークドライバ
ThinkPadに搭載されているNICは`lspci`や`hwinfo`で調べられる。
```
[takage@lilienne ~]$ lspci | egrep -i 'ether|network'
00:1f.6 Ethernet controller: Intel Corporation Ethernet Connection I219-LM (rev 21)
04:00.0 Network controller: Intel Corporation Wireless 8260 (rev 3a)
```

```
[takage@lilienne ~]$ hwinfo --wlan --netcard | grep Model
  Model: "Intel Ethernet Connection I219-LM"
  Model: "Intel Wireless 8260"
```

例えば Intel Wireless 8260 のドライバは以下のリンクから取得できる。
<https://www.intel.com/content/www/us/en/support/articles/000005511/wireless.html>

実際には、OS側で自動でファームウェアをインストールしているものも多い。インストール済みのファームウェアは `/lib/firmware/` 以下に置かれている。
```
[takage@lilienne ~]$ sha256sum /lib/firmware/iwlwifi-8000C-13.ucode
ae56b2fb995b05dcdc0226516b894e86bbb1254f453d700dddb2660b55b6a1ea  /lib/firmware/iwlwifi-8000C-13.ucode
[takage@lilienne ~]$ sha256sum Downloads/iwlwifi-8000-ucode-25.30.13.0/iwlwifi-8000C-13.ucode
ae56b2fb995b05dcdc0226516b894e86bbb1254f453d700dddb2660b55b6a1ea  Downloads/iwlwifi-8000-ucode-25.30.13.0/iwlwifi-8000C-13.ucode
```

ドライバ名やバージョンは `ethtool` でも調べられる。
```
[takage@lilienne ~]$ ethtool -i enp0s31f6
driver: e1000e
version: 5.10.63-1-MANJARO
firmware-version: 0.13-3
expansion-rom-version: 
bus-info: 0000:00:1f.6
supports-statistics: yes
supports-test: yes
supports-eeprom-access: yes
supports-register-dump: yes
supports-priv-flags: yes
[takage@lilienne ~]$ ethtool -i wlp4s0
driver: iwlwifi
version: 5.10.63-1-MANJARO
firmware-version: 36.ca7b901d.0 8000C-36.ucode
expansion-rom-version: 
bus-info: 0000:04:00.0
supports-statistics: yes
supports-test: no
supports-eeprom-access: no
supports-register-dump: no
supports-priv-flags: no
```

## モニタリング
RX/TX の監視には `sar` が使える。
```
[takage@lilienne ~]$ sar -n DEV 1 1
Linux 5.10.63-1-MANJARO (lilienne) 	2021年09月18日 	_x86_64_	(4 CPU)

16時02分33秒     IFACE   rxpck/s   txpck/s    rxkB/s    txkB/s   rxcmp/s   txcmp/s  rxmcst/s   %ifutil
16時02分34秒        lo      0.00      0.00      0.00      0.00      0.00      0.00      0.00      0.00
16時02分34秒 enp0s31f6      0.00      0.00      0.00      0.00      0.00      0.00      0.00      0.00
16時02分34秒    wlp4s0      1.00      1.00      0.05      0.08      0.00      0.00      0.00      0.00

平均値:      IFACE   rxpck/s   txpck/s    rxkB/s    txkB/s   rxcmp/s   txcmp/s  rxmcst/s   %ifutil
平均値:         lo      0.00      0.00      0.00      0.00      0.00      0.00      0.00      0.00
平均値:  enp0s31f6      0.00      0.00      0.00      0.00      0.00      0.00      0.00      0.00
平均値:     wlp4s0      1.00      1.00      0.05      0.08      0.00      0.00      0.00      0.00

```
統計は `ifconfig` で確認できる。
```
[takage@lilienne ~]$ ifconfig wlp4s0
wlp4s0: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
        inet 192.168.0.6  netmask 255.255.255.0  broadcast 192.168.0.255
        ether 14:ab:c5:61:97:2a  txqueuelen 1000  (Ethernet)
        RX packets 41669  bytes 38836380 (37.0 MiB)
        RX errors 0  dropped 0  overruns 0  frame 0 TX packets 25573  bytes 5441336 (5.1 MiB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

```
