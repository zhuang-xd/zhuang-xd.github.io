---
title: "android: adb替换android开机动画"
date: 2026-12-10
tags:
  - documents
public: true
star: false
---
# android: adb替换android开机动画

## 解锁bootloader获得adb root权限

```shell
C:\Users\xiaodong.zhuang>adb root
adbd is already running as root

C:\Users\xiaodong.zhuang>adb remount
Successfully disabled verity
Using overlayfs for /system
Using overlayfs for /system_ext
Using overlayfs for /vendor
Using overlayfs for /product
Using overlayfs for /vendor_dlkm
Using overlayfs for /odm_dlkm
Using overlayfs for /system_dlkm
Verity disabled; overlayfs enabled.
Now reboot your device for settings to take effect

C:\Users\xiaodong.zhuang>adb root
restarting adbd as root

C:\Users\xiaodong.zhuang>adb remount
Verity is already disabled
Remounted /system as RW
Remounted /system_ext as RW
Remounted /vendor as RW
Remounted /product as RW
Remounted /vendor_dlkm as RW
Remounted /odm_dlkm as RW
Remounted /system_dlkm as RW
Remount succeeded

C:\Users\xiaodong.zhuang>adb shell
PUBLIC:/ # cd /pro
proc/     product/
PUBLIC:/ # cd /product/
PUBLIC:/product # ls
app  etc  lib  lib64  media  overlay  priv-app
PUBLIC:/product # cd media/
PUBLIC:/product/media # ls
audio  bootanimation.zip  bootaudio.mp3  shutanimation.zip  shutaudio.mp3
PUBLIC:/product/media # cp bootanimation.zip boo
bootanimation.zip   bootaudio.mp3
PUBLIC:/product/media # cp bootanimation.zip bootanimation.zip-bak
PUBLIC:/product/media # 
```
## 替换

进入 `bootanimation` 目录 执行下面的命令（安卓需要特殊的zip，需要在linux中执行）
```shell
zip -0qry -i '*.txt' '*.png' '*.jpg' '*.wav' @ ../bootanimation_new.zip desc.txt part*
```

adb push上去
```shell
adb push ../bootanimation_new.zip /sdcard/bootanimation.zip
```

用root adb操作
```shell
C:\Users\xiaodong.zhuang>adb root

C:\Users\xiaodong.zhuang>adb remount
Verity is already disabled
Remounted /system as RW
Remounted /system_ext as RW
Remounted /vendor as RW
Remounted /product as RW
Remounted /vendor_dlkm as RW
Remounted /odm_dlkm as RW
Remounted /system_dlkm as RW
Remount succeeded

C:\Users\xiaodong.zhuang>adb shell
PUBLIC:/product/media # mv /sdcard/bootanimation.zip .
PUBLIC:/product/media # chmod 644 bootanimation.zip
PUBLIC:/product/media # chown root:root bootanimation.zip
PUBLIC:/product/media # reboot
```