# Freebox E2 8.6 („OpenPLi 8.6”)

Najczęściej spotykany obraz na używanych nBoxach. W opisach sklepów i forów
występuje jako „OpenPLi 8.6”, „E2 8.6 Freebox”, „8,6 BXZB BZZB BSKA BSLA”.
Plik `/etc/image-version` ma `version=0860201406250000` (8.6, 2014-06-25).
Program `enigma2` leży w `/usr/local/bin/`, nie w `/usr/bin/`.

W internecie są co najmniej cztery składanki tego samego obrazu — **enigma jest
w nich identyczna**, różnią się dodatkami. Porównanie w tabeli:
[[Obrazy nBox|Obrazy-nBox]].

## sat-mar.com.pl, 2015-10-23

- `OPENPLI 8,6 23.10.15 POD SPLITERY N.LISTA NC+P N.OSCAM .POPRAW.SZYBKIE WYSZUKIWANIE`
  — na stronie sat-mar już go nie ma; kopia jest jako załącznik (47 MB, po
  zalogowaniu) w [poście na elektroda.pl z 12.05.2016](https://www.elektroda.pl/rtvforum/topic3202246.html#15667491).
  „23.10.15” to data, nie rok 2023.
- **baza obrazu z jacektorun.pl**: 4260 plików identycznych, różnice to
  głównie listy kanałów i dodatki dołożone w 2016
- jądro `2.6.32.59_stm24_0211` (2014), identyczne jak w jacektorun.pl
- „pod splitery”: oba tunery mają ustawiony DiSEqC A = Hot Bird 13°E,
  B = Astra 19,2°E
- „nowa lista NC+”: listy kanałów z 24.10.2015, FastSearch v1.3 z poprawką
  dla NC+ (HB i HB-Astra)
- „nowy oscam”: oscam 10943 (`1.20-unstable`) jako domyślny softcam, do tego
  oscam 4709 / 7119 / 8648, mgcamd 1.35 / 1.38, newcs 1.65, gbox 8.06;
  `oscam.server` ma tylko czytnik karty `sci0`
- **bez IPTVPlayera**, bez ClearMem, PermanentTimeshift, AutoStandby,
  SHOUTcast, WeatherPlugin — to wszystko dołożył dopiero obraz z 2016
- skórki: Elgato-HD, PKT_GoldHD / RedHD / SilverHD, BigPicon, blackGlass-HD,
  infinityHD-nbox
- `/etc/network/interfaces` ma statyczny adres Wi-Fi `ra0` z sieci autora
  obrazu (karta jest wyłączona w `wlan.conf`, `eth0` dostaje adres z DHCP)
- przy rozpakowaniu `oscam8648` i `gbox806` wyszły ucięte (błąd dekompresji
  jffs2) — jeśli mają być używane, sprawdzić je na boxie

## jacektorun.pl, 2016-09-19

- [Nbox_5800_Enigma2_FB_8.6_openPLI_z_dodatkami.zip](https://www.jacektorun.pl/Nbox_5800_Enigma2_FB_8.6_openPLI_z_dodatkami.zip)
- obraz sat-mar z 2015 z dodatkami i nowszymi listami kanałów
- **starsze jądro** `2.6.32.59_stm24_0211` (2014), `kernel.img` 2 MB
- najwięcej dodatków: PermanentTimeshift, AutoStandby, SHOUTcast,
  WeatherPlugin, 4tube, beeg, djcrashUpdater, ClearMem
- softcamy: oscam 4709, 7119, 8648 (+ lite), gbox 8.06, mgcamd 1.35 / 1.38,
  newcs 1.65, sbox — kilkanaście gotowych skryptów `softcam.*`
- dołączony `info.txt`: stara wersja IPTV i oscama, lista kanałów do
  aktualizacji (szybkie wyszukiwanie NC+/Polsat w menu), ostrzeżenie, by przy
  timeshifcie nie usypiać dysku krócej niż po 1 min
- brak przełącznika Conax pairing, brak obsługi tunera DVB-T `sms1140`

## sat-mar.com.pl, 2017-12-17

- [17.12.17 OPENPLI 8,6 BXZB BZZB BSKA BSLA MODCHIP OSCAM POD KARTY CAMELEON ZMODYFIKOWNE PLUS DODATKI.rar](https://sat-mar.com.pl/pliki-do-nboxa/)
- jądro `2.6.32.61_stm24_0217` (2015-06-04)
- nowe względem 2016: Conax pairing (`/var/config/conax.conf`,
  `oscam_conax_pairing`), DVB-T `sms1140`, MyUpdater,
  RangoPolishChannelsUpdater, wtyczka HDD
- odpadły: PermanentTimeshift, AutoStandby, SHOUTcast, Weather, 4tube, beeg,
  ClearMem
- softcamy: oscam 7119, 10670, 11281, 11390, 11391, mgcamd 1.35, newcs 1.65
- `update.img` z 2012 roku, bez sprawdzania sumy kontrolnej

## sat-mar.com.pl, 2019-03-26

- [26_03_19 OPENPLI 8_6 BXZB BZZB BSKA BSLA MODCHIP OSCAM POD KARTY CAMELEON ZMODYFIKOWNE PLUS DODATKI.rar](https://sat-mar.com.pl/pliki-do-nboxa/)
- **to samo jądro co 2017** (różni się tylko wypełnieniem pliku)
- rootfs mniejszy (52 MB zamiast 63 MB): wyrzucone skórki Elgato/PKT/BigPicon,
  IPTVPlayer został jako pusty katalog `locale`
- nowe: ClearMem 1.09, SystemBackup, CronManager 2.3 i start `crond`
  w `rcS`, `fastsearch-fixed` 1.31, OpenWebif 1.2.0, sterowniki Wi-Fi
  `8192cu`, `8712u`, `rt2870sta`, `mt7601sta`, enigma startowana
  z `LD_PRELOAD` OpenSSL 1.0.0
- softcamy: oscam 11431 i 11431_FEDC, `oscam_conax_pairing`
- `update.img` **sprawdza CRC32** obu plików przed zapisem i po odczycie
  z NAND (na starym U-Boocie bez `crc32` pisze bez sprawdzania)
- ⚠️ `rcS` ustawia stały MAC `00:03:91:92:93:75` i `promisc` — patrz
  [[Obrazy nBox|Obrazy-nBox#na-co-uważać]]

## Wspólne dla wszystkich

- NAND: `mtd0` `rootfs` 60 MB (jffs2), `mtd1` `kernel` 4 MB;
  `root=/dev/mtdblock0 rootfstype=jffs2 init=/bin/devinit`
- start: `/etc/init.d/rcS` ładuje moduły wg `/proc/boxtype`, firmware
  audio/wideo (`ustslave`), sieć, softcam (`/var/bin/softcam` → symlink na
  wybrany skrypt), na końcu enigmę w pętli (kod wyjścia 1 = wyłącz,
  2 = reboot, 3 = restart enigmy)
- `date -s "197012122000"` w `rcS`, bez NTP
- konfiguracja oscama w `/var/keys/oscam_sci0/`, webif `:8888`
- dodatki konfiguruje wtyczka E2Manager (pliki w `/var/config`)

## Wgrywanie

`kernel.img`, `rootfs.img` i `update.img` na pendrive FAT32, box startuje
z pendrive'em w porcie USB — U-Boot wykonuje `update.img` (komunikaty na
wyświetlaczu: `L--1` / `S--1` wczytanie i zapis jądra, `L--2` / `S--2`
rootfs, `-OK-` koniec; `LE-x` = brak pliku, w 2019 `CR-x` / `CS-x` = zła
suma kontrolna).
