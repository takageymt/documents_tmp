# Build Japanese Environment
---

## Install fcitx-mozc
**Fcitx** is an input method framework and **fcitx-mozc** is a OpenSource Japanese input method editor(IME) promoted by Google Japanese Input.
```
$ sudo pacman -Syyu fcitx-mozc
```

then set variables in `~/.xprofile`.
```
export GTK_IM_MODULE=fcitx
export QT_IM_MODULE=fcitx
export XMODIFIERS=@im=fcitx
```
My environment is Xfce and LightDM so X11 sessions run `~/.xprofile` when they start up.

## Install Noto CJK
Noto CJK is used for Japanese environment in Ubuntu.
```
$ sudo pacman -Syyu not-fonts-cjk
```


## References
<https://blog.inagaki.in/post/manjaro-linux-japanese-environment/>
<https://wiki.archlinux.org/index.php/fcitx>
<https://wiki.archlinux.org/index.php/xfce>
