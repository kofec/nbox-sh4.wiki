# GraterliaOS

Obraz zespołu Graterlia: [Graterlia_OS_ADB5800xx_rootfs_gui.tar.gz](https://graterlia.tv/download/sh4/Graterlia_OS_ADB5800xx_rootfs_gui.tar.gz)
(31 MB, plik z 2021-02-26, pakiety w środku do 2019). Dokładniejsze notatki
o działaniu systemu: [docs/graterlia.md](https://github.com/kofec/nbox-sh4/blob/master/docs/graterlia.md).

## Co w środku

- **enigma2** `2016.09.11-22` — OpenPLi z gałęzi Graterlii
  ([herpoi/GraterliaOS-OpenPLi](https://github.com/herpoi/GraterliaOS-OpenPLi),
  `master` z 2016-09-11)
- **jądro** `2.6.32.61_stm24_0217` (pakiet `kernel-core-default-gos`
  2.6.32.61.0217.06, build 2016-06-29) w `/boot/uImage.gz`; ta sama wersja co
  w Freeboxach 2017/2019, ale inny build — źródła i łatki w
  [mickeyreg/cdk](https://github.com/mickeyreg/cdk), moduły w
  [mickeyreg/driver](https://github.com/mickeyreg/driver)
- Python 2.7.12, glibc 2.14.1, gcc 4.8.3 (libstdc++), busybox 1.28.4,
  OpenSSL 1.0.2r, GStreamer 1.11.1, dropbear 2018.76, vsftpd 3.0.3,
  ntpdate 4.2.8p11, tzdata 2019a
- **opkg** z feedem `http://repositoryfix.graterlia.tv/sh4` (arch `sh4`,
  `adb5800xx`, `all`) — 94 pakiety w obrazie, resztę (oscam `oscam-gos`,
  wtyczki) doinstalowuje się z feedu
- wtyczki w obrazie: OpenWebif 0.4.8, GraphMultiEPG, HDMI-CEC 0.3.9,
  DiseqcTester, FrontPanel, NetworkBrowser, SatelliteEquipmentControl,
  Satfinder, SkinSelector, SoftwareManager, Videomode; skórka DefaultHD
- skrypty startowe `g*` w `/etc/init.d` (`gmodules_init`, `gstm`, `gui`,
  `gdropbear`, `gtelnetd`, `gfrontpanel`, …), `chkconfig`, sysvinit

## Różnice względem Freeboxa 8.6

| | Freebox 8.6 | Graterlia |
|---|---|---|
| enigma | 2014, `/usr/local/bin/enigma2` | 2016, `/usr/bin/enigma2` |
| Python | 2.6 | 2.7 |
| SSH | brak | dropbear |
| zegar | `date -s 1970…` | `ntpd` / `ntpdate` |
| pakiety | ręcznie, brak bazy opkg | opkg + feed |
| dodatki w obrazie | dużo (IPTV, softcamy, skórki) | minimum, reszta z feedu |
| softcam | kilka oscamów + inne w `/var/bin` | `oscam-gos` z feedu albo własny |
| moduły | 46–53 w `/lib/modules` | 39 (bez Wi-Fi USB i DVB-T USB) |

## Uwagi

- Bez feedu (serwer niedostępny) zostaje goły system — warto trzymać kopię
  potrzebnych `.ipk`.
- Moduły jądra budowane pod Graterlię (`vermagic 2.6.32.61_stm24_0217
  preempt mod_unload SH4LE`) — toolchain i drzewo jądra w
  [nbox-sh4/sh4](https://github.com/kofec/nbox-sh4/tree/master/sh4).
