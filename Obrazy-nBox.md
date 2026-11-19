# Obrazy dla nBoxa ADB 5800 — porównanie

Stan na listopad 2026. Każdy obraz pobrany, rozpakowany (jffs2 przez
[jefferson](https://github.com/onekey-sec/jefferson)) i przejrzany plik po pliku.

| | Freebox 8.6 — jacektorun.pl | Freebox 8.6 — sat-mar 2017 | Freebox 8.6 — sat-mar 2019 | GraterliaOS |
|---|---|---|---|---|
| plik | [`Nbox_5800_Enigma2_FB_8.6_openPLI_z_dodatkami.zip`](https://www.jacektorun.pl/Nbox_5800_Enigma2_FB_8.6_openPLI_z_dodatkami.zip) (56 MB) | [`17.12.17 OPENPLI 8,6 … .rar`](https://sat-mar.com.pl/pliki-do-nboxa/) (54 MB) | [`26_03_19 OPENPLI 8_6 … .rar`](https://sat-mar.com.pl/pliki-do-nboxa/) (49 MB) | [`Graterlia_OS_ADB5800xx_rootfs_gui.tar.gz`](https://graterlia.tv/download/sh4/Graterlia_OS_ADB5800xx_rootfs_gui.tar.gz) (31 MB) |
| data plików | 2016-09-19 | 2017-12-16 | 2019-02-08 | 2021-02-26 (pakiety do 2019) |
| postać | `kernel.img` + `rootfs.img` (jffs2) + `update.img` — do NAND z pendrive'a | j.w. | j.w. | rootfs w `tar.gz`, jądro w `/boot/uImage.gz` |
| enigma2 | Freebox E2 „8.6” (`/etc/image-version` = `0860201406250000`) | **ta sama binarka** `/usr/local/bin/enigma2` | **ta sama binarka** | OpenPLi/GOS `2016.09.11-22` |
| jądro | `2.6.32.59_stm24_0211`, build 2014-06-28 | `2.6.32.61_stm24_0217`, build 2015-06-04 | **to samo jądro co 2017** | `2.6.32.61_stm24_0217`, build 2016-06-29 (inny build) |
| Python | 2.6 | 2.6 | 2.6 | 2.7.12 |
| busybox | 1.19.3 | 1.19.3 | 1.19.3 | 1.28.4 |
| glibc | 2.10.1 | 2.10.1 | 2.10.1 | 2.14.1 |
| libcrypto / libssl | 0.9.7, 0.9.8, 1.0.0 / — | j.w. | j.w. + `libssl.so.1.0.0` | 1.0.2r |
| dostęp zdalny | telnet bez hasła, FTP | j.w. | j.w. | SSH (dropbear 2018.76), telnet, FTP |
| pakiety opkg | prawie brak (2 wpisy) | brak | 3 wpisy | pełna baza (94 pakiety), feed `repositoryfix.graterlia.tv/sh4` |
| OpenWebif | 0.1.3 | 0.1.3 | 1.2.0 | 0.4.8 |
| IPTVPlayer | jest (44.00.17.00) | jest (53.00.04.00) | **tylko katalog `locale`** — do doinstalowania | brak |
| softcamy w `/var/bin` | oscam 4709 / 7119 / 8648 (1.10rc), gbox 8.06, mgcamd 1.35 i 1.38, newcs 1.65, sbox | oscam 7119 / 10670 / 11281 / 11390 / 11391, `oscam_conax_pairing`, mgcamd 1.35, newcs 1.65 | oscam 11431 i 11431_FEDC, `oscam_conax_pairing` | brak (pakiet `oscam-gos` z feedu) |
| zapis do NAND | bez sprawdzania | bez sprawdzania | **CRC32 przed i po zapisie** | — |

Czwarty, najstarszy wariant to obraz sat-mar z 23.10.2015 („pod splitery,
nowa lista NC+, nowy oscam”), dostępny już tylko jako załącznik na elektroda.pl.
Jest bazą paczki z jacektorun.pl: to samo jądro `0211`, ta sama enigma, ale bez
IPTVPlayera i dodatków z 2016, za to z oscamem 10943. Opis:
[[Freebox E2 8.6|Freebox-E2-8.6]].

Wniosek: obrazy „OpenPLi 8.6” to **ten sam Freebox E2 z 2014 roku** —
plik `enigma2` jest w nich bajt w bajt identyczny. Różnią się jądrem (2016 ma
starsze), zestawem softcamów, wtyczek, skórek i list kanałów. Graterlia to inny
system: nowsza enigma, Python 2.7, menedżer pakietów z działającym feedem, SSH.

## Wtyczki

✅ jest, — brak.

| wtyczka | jacektorun 2016 | sat-mar 2017 | sat-mar 2019 | Graterlia |
|---|:-:|:-:|:-:|:-:|
| OpenWebif | ✅ | ✅ | ✅ | ✅ |
| WebInterface (stary webif) | ✅ | ✅ | ✅ | — |
| GraphMultiEPG | ✅ | ✅ | ✅ | ✅ |
| EPGSearch, EPGRefresh | ✅ | ✅ | ✅ | — |
| IPTVPlayer | ✅ | ✅ | pusty | — |
| E2Manager (ustawienia nBoxa, kopie) | ✅ | ✅ | ✅ | — |
| SCManager (wybór softcamu) | ✅ | ✅ | ✅ | — |
| DMnapi, DreamExplorer, FreePlayer, ZapHistoryBrowser, Tuxtxt, SocketMMI, inHDcontroler | ✅ | ✅ | ✅ | — |
| ClearMem | ✅ | — | ✅ 1.09 | — |
| MyUpdater | — | ✅ | ✅ | — |
| SystemBackup | — | — | ✅ | — |
| CronManager | — | — | ✅ 2.3 | — |
| RangoPolishChannelsUpdater | — | ✅ | — | — |
| PermanentTimeshift, AutoStandby, SHOUTcast, WeatherPlugin, 4tube, beeg, djcrashUpdater | ✅ | — | — | — |
| SoftwareManager | — | — | — | ✅ |
| CEC | ✅ | ✅ | ✅ | ✅ (hdmicec 0.3.9) |
| FastSearch | ✅ | ✅ | ✅ (`fastsearch-fixed` 1.31) | — |
| TempFanControl | ✅ | ✅ | ✅ | — (wentylator skryptem) |
| HDD | — | ✅ | ✅ | — |
| AutomaticVolumeAdjustment, Assignbutton, OSD3DSetup, OSDPositionSetup, PositionerSetup, Hotplug, WirelessLan | ✅ | ✅ | ✅ | — |
| DiseqcTester | — | — | — | ✅ |
| FrontPanel, NetworkBrowser, SatelliteEquipmentControl, Satfinder, SkinSelector, Videomode | ✅ | ✅ | ✅ | ✅ |

Skórki: 2016 i 2017 mają Elgato-HD (kilka odmian), PKT_GoldHD / RedHD /
SilverHD, BigPicon, blackGlass-HD, infinityHD-nbox; 2019 tylko blackGlass-HD
i infinityHD-nbox; Graterlia — DefaultHD.

## Na co uważać

1. **Zegar ustawiany na 1970.** Skrypt startowy wszystkich trzech Freeboxów
   robi `date -s "197012122000"`, a NTP w obrazie nie ma. Czas przychodzi
   dopiero z transpondera (DVB TDT), po starcie enigmy. Softcam startuje
   wcześniej i widzi skok zegara o kilkadziesiąt lat — oscam potrafi się na
   tym „nauczyć” złego cyklu ECM i odrzucać ECM do zmiany kanału. Graterlia
   ma `ntpd` / `ntpdate`.
2. **Stały MAC w sat-mar 2019.** `rcS` ustawia `eth0` na
   `00:03:91:92:93:75` i włącza tryb `promisc`. Każdy box po wgraniu tego
   obrazu ma ten sam adres — dwa takie boxy w jednej sieci się gryzą (DHCP,
   ARP). Warto usunąć te dwie linie z `/etc/init.d/rcS` albo podać własny MAC.
   W obrazie z 2016 te linie są zakomentowane, w 2017 ich nie ma.
3. **Pełny NAND.** Rootfs Freeboxów zajmuje 52–63 MB z 60 MB partycji;
   po kilku latach używania zostaje 1–2 MB. Wtyczki i IPTVPlayera lepiej
   trzymać na dysku (symlink do `/hdd`).
4. **Bezpieczeństwo.** Freeboxy mają telnet i FTP bez hasła, portmap,
   streamproxy `:8001`, oscam webif `:8888` dostępny z sieci prywatnych.
   Nie wystawiać boxa do internetu; hasło roota ustawić `passwd`.
5. **Konfiguracja softcamu.** W `/var/keys/oscam_sci0/` obrazy mają gotowe
   pliki `oscam.server` — po kupnie używanego boxa warto je przejrzeć, bo
   często zostają czytniki poprzedniego właściciela.
6. **Conax pairing.** 2017 i 2019 mają przełącznik `/var/config/conax.conf`
   (`pairing=on/off`), który ładuje `stmdvb.ko` z `pairing=1`, i osobny
   `oscam_conax_pairing` (1.10rc) z konfiguracją w
   `/var/keys/oscam_sci0_conax_pairing`.
7. **Jądro 2016 jest inne.** Moduły z obrazów 2017/2019 i z Graterlii
   (`vermagic 2.6.32.61_stm24_0217`) nie załadują się na jądrze `0211`
   z obrazu jacektorun.pl — i odwrotnie.
8. **Python 2.6 vs 2.7.** Wtyczki pisane pod Graterlię (Python 2.7, np.
   [NBoxCEC](https://github.com/kofec/nbox-sh4/tree/master/enigma2/NBoxCEC))
   nie były sprawdzane na Freeboxie z Pythonem 2.6.

## Ustawienia Freeboxa w `/var/config`

Pliki czytane przez `/etc/init.d/rcS` (zmienia je wtyczka E2Manager):

| plik | wartość domyślna | co robi |
|---|---|---|
| `wlan.conf` | `rt5370` (2016, 2017), `off` (2019) | sterownik karty Wi-Fi USB: `rt3070`, `rt5370`, `8192cu`, `8712u`, `rt2870sta`, `mt7601sta` |
| `dvbt.conf` | `off` | tuner DVB-T na USB: `as102`, `sms1140` (od 2017) |
| `sci.conf` | `nbox` | tryb drugiego czytnika kart (`nbox` / `tda8004`) |
| `conax.conf` | `pairing=off` | od 2017, patrz wyżej |
| `dts.conf` | `off` | firmware audio z DTS |
| `vfd.conf` | `off` | który sterownik panelu przedniego |
| `remote.conf` | `xmp` / `raw` | pilot |
| `swap.conf`, `usb_serial.conf`, `lib.conf` | `off`, `off`, `libeplayer3` | swap, przejściówki USB-RS232, odtwarzacz |
