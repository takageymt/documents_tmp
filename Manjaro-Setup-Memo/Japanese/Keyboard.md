# Keyboard Setup
ThinkPadのキーボード配列がJPだったからキーマップもJPに設定してたけど、使いづらいからUSに変えた。Fcitx-mozc での日本語入力は残す。

## 変更方法の概要
- `localectl` でXの設定ファイルを変更する
    - `/etc/X11/xorg.conf.d/00-keyboard.conf` が変更される
- `/etc/default/keyboard` を変更する
    - 意味があったかは不明
- Fcitx(mozc) のMozcのキーボードレイアウトを英語に変更する
    - IM使用時のキーマップもUSにするため
- Fcitx(mozc) の入力メソッドに英語(US)を追加して最上位にする
    - これをしないと、端末エミュレータからフォーカスが外れたときやIMを切り替えたときにJPに戻ってしまう

## 変更前の設定
```
[takage@lilienne ~]$ cat /etc/X11/xorg.conf.d/00-keyboard.conf 
# Read and parsed by systemd-localed. It's probably wise not to edit this file
# manually too freely.
Section "InputClass"
        Identifier "system-keyboard"
        MatchIsKeyboard "on"
        Option "XkbLayout" "jp"
        Option "XkbOptions" "ctrl:swapcaps"
EndSection
[takage@lilienne ~]$ setxkbmap -print -verbose 10
Setting verbose level to 10
locale is C
Trying to load rules file ./rules/evdev...
Trying to load rules file /usr/share/X11/xkb/rules/evdev...
Success.
Applied rules from evdev:
rules:      evdev
model:      pc105
layout:     jp,us
variant:    ,
Trying to build keymap using the following components:
keycodes:   evdev+aliases(qwerty)
types:      complete
compat:     complete
symbols:    pc+jp+us:2+inet(evdev)
geometry:   pc(pc105)
xkb_keymap {
	xkb_keycodes  { include "evdev+aliases(qwerty)"	};
	xkb_types     { include "complete"	};
	xkb_compat    { include "complete"	};
	xkb_symbols   { include "pc+jp+us:2+inet(evdev)"	};
	xkb_geometry  { include "pc(pc105)"	};
};
[takage@lilienne ~]$ cat /etc/default/keyboard
# KEYBOARD CONFIGURATION FILE

# Consult the keyboard(5) manual page.

XKBMODEL=""
XKBLAYOUT="jp"
XKBVARIANT=""
XKBOPTIONS=""

BACKSPACE="guess"
```

## 変更後の設定
```
[takage@lilienne ~]$ setxkbmap -print -verbose 10
Setting verbose level to 10
locale is C
Trying to load rules file ./rules/evdev...
Trying to load rules file /usr/share/X11/xkb/rules/evdev...
Success.
Applied rules from evdev:
rules:      evdev
model:      hhk
layout:     us
Trying to build keymap using the following components:
keycodes:   evdev+aliases(qwerty)
types:      complete
compat:     complete
symbols:    pc+us+inet(evdev)
geometry:   hhk(basic)
xkb_keymap {
	xkb_keycodes  { include "evdev+aliases(qwerty)"	};
	xkb_types     { include "complete"	};
	xkb_compat    { include "complete"	};
	xkb_symbols   { include "pc+us+inet(evdev)"	};
	xkb_geometry  { include "hhk(basic)"	};
};
[takage@lilienne ~]$ cat /etc/X11/xorg.conf.d/00-keyboard.conf 
# Written by systemd-localed(8), read by systemd-localed and Xorg. It's
# probably wise not to edit this file manually. Use localectl(1) to
# instruct systemd-localed to update it.
Section "InputClass"
        Identifier "system-keyboard"
        MatchIsKeyboard "on"
        Option "XkbLayout" "us"
        Option "XkbModel" "hhk"
EndSection
[takage@lilienne ~]$ cat /etc/default/keyboard 
# KEYBOARD CONFIGURATION FILE

# Consult the keyboard(5) manual page.

XKBMODEL=""
XKBLAYOUT="us"
XKBVARIANT=""
XKBOPTIONS=""

BACKSPACE="guess"
```

## `setxkbmap` で切り替える
`setxkbmap` を使うと、セッション内のキーマップを変更できる。ただしDEの場合、端末エミュレータからフォーカスが外れると、Fcitx(mozc)の設定で上書きされて元に戻ってしまうようだ。
PC105(標準的なノートPCのキーボード)のUSレイアウトで、左CtrlとCapsLock入れ替えて設定する場合は次の通り。
```
[takage@lilienne ~]$ setxkbmap -model pc105 -layout us -option ctrl:swapcaps
[takage@lilienne ~]$ setxkbmap -print -verbose 10
Setting verbose level to 10
locale is C
Trying to load rules file ./rules/evdev...
Trying to load rules file /usr/share/X11/xkb/rules/evdev...
Success.
Applied rules from evdev:
rules:      evdev
model:      pc105
layout:     us
options:    ctrl:swapcaps
Trying to build keymap using the following components:
keycodes:   evdev+aliases(qwerty)
types:      complete
compat:     complete
symbols:    pc+us+inet(evdev)+ctrl(swapcaps)
geometry:   pc(pc105)
xkb_keymap {
	xkb_keycodes  { include "evdev+aliases(qwerty)"	};
	xkb_types     { include "complete"	};
	xkb_compat    { include "complete"	};
	xkb_symbols   { include "pc+us+inet(evdev)+ctrl(swapcaps)"	};
	xkb_geometry  { include "pc(pc105)"	};
};
```

今回は、HHKBを外付けキーボードとして利用したかったため、モデルは `hhk` にした。
```
[takage@lilienne ~]$ grep Happy /usr/share/X11/xkb/rules/base.lst
  macintosh_hhk   Happy Hacking for Mac
  hhk             Happy Hacking
```
```
[takage@lilienne ~]$ setxkbmap -model hhk -layout us
[takage@lilienne ~]$ setxkbmap -print -verbose 10
Setting verbose level to 10
locale is C
Trying to load rules file ./rules/evdev...
Trying to load rules file /usr/share/X11/xkb/rules/evdev...
Success.
Applied rules from evdev:
rules:      evdev
model:      hhk
layout:     us
Trying to build keymap using the following components:
keycodes:   evdev+aliases(qwerty)
types:      complete
compat:     complete
symbols:    pc+us+inet(evdev)
geometry:   hhk(basic)
xkb_keymap {
	xkb_keycodes  { include "evdev+aliases(qwerty)"	};
	xkb_types     { include "complete"	};
	xkb_compat    { include "complete"	};
	xkb_symbols   { include "pc+us+inet(evdev)"	};
	xkb_geometry  { include "hhk(basic)"	};
};
```

## `localectl` でXの設定ファイルを変更する
`setxkbmap` はセッション内でのみ有効。`localectl` でXの設定ファイルを更新すると、キーボード設定の変更がシステム全体で適用されるようになる。
```
[takage@lilienne ~]$ localectl set-x11-keymap us hhk
[takage@lilienne ~]$ cat /etc/X11/xorg.conf.d/00-keyboard.conf
# Written by systemd-localed(8), read by systemd-localed and Xorg. It's
# probably wise not to edit this file manually. Use localectl(1) to
# instruct systemd-localed to update it.
Section "InputClass"
        Identifier "system-keyboard"
        MatchIsKeyboard "on"
        Option "XkbLayout" "us"
        Option "XkbModel" "hhk"
EndSection
```

<https://jun-networks.hatenablog.com/entry/2019/11/20/160003>
