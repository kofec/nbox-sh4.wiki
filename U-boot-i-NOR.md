# U-boot i pamięć NOR

U-boot nBoxa siedzi w 4 MB pamięci **NOR** (ST M28W320, komendy Intela), a nie
w NAND z systemem. Boxy przerabiane pod enigmę mają zwykle pakiet **„Duo Multiboot
v2 Multi MAC”** (09.2013, pliki i opisy na
[jacektorun.pl](https://www.jacektorun.pl/Opisy_i_soft.html); opis menu też na
[mariusz147.htw.pl](http://mariusz147.htw.pl/opis_duo_multiboot_v2_tunery.php)).
Niżej układ sprawdzony na zrzucie NOR jednego boxa ze zworką A20 — na innych
pakietach albo bez zworki adresy mogą być inne.

## Dwa u-booty

| u-boot | w NOR | adres CPU | do czego |
|---|---|---|---|
| **Freebox** (`U-Boot FbCRC`, 2011) | `0x0` | `a0200000` | obrazy Freebox / enigma |
| **B4Team** (`U-Boot 1.3.1`, 2012) | `0x80000` | `a0280000` | Nebula, Hyperion, PKT; też start Freeboksa z NAND |

Po włączeniu startuje Freebox. Gdy pod NOR `0xe0000` leży znacznik `u-b4`,
przechodzi do B4Team. Wybór jest więc zapamiętany w NOR i zostaje po restarcie:

- z B4Team do Freeboksa: pozycja **`Fb-uboot`** (`Fb-u` na wyświetlaczu) — kasuje
  znacznik i skacze do Freeboksa;
- z Freeboksa do B4Team: pozycja **`u-b4`** — ustawia znacznik.

Ze zworką A20 połowy 4 MB są lustrem, więc `a0000000` i `a0200000` to ta sama
pamięć.

## Menu B4Team (zestaw ENV1)

Pozycję wybiera się strzałkami w ciągu `bootmenutimeout` (5 s).
Pozycje ze `saveenv` zostają domyślne do następnej zmiany.

| nr | pozycja | co robi |
|---|---|---|
| 0 | `n-NEbula` | jądro z NAND od `0x0` (3 MB), `root=/dev/mtdblock3` |
| 1 | `Fb-uboot` | przejście do u-boota Freebox (zostaje po restarcie) |
| 2 | `ENV2 BSLA+Hdd` | następny zestaw środowiska, patrz niżej |
| 3 | `USH1` | `/boot/uImage` z USB `0:1`, `root=/dev/sdb1` (gdy na SATA jest dysk) |
| 4–6 | `USB1`–`USB3` | `/boot/uImage` z USB `0:1`–`0:3`, `root=/dev/sda1`–`sda3` |
| 7 | `n-HYPERION` | jądro z NAND od `0x0`, `root=/dev/mtdblock1` |
| 8 | `n-Fbox` | jądro z NAND od `0x3c00000` (3 MB), `root=/dev/mtdblock0` — Freebox 7.x/8.x i GraterliaOS |
| 9 | `UPDT` | skrypt `update` z pendrive'a (FAT): `fatload usb 0:1 a4000000 update; autoscr` |

## Zestawy ENV i powtarzające się MAC-i

Aktywne środowisko B4Team leży pod NOR `0x60000` (64 KB, CPU `a0260000`). Pozycja
`ENVn` kasuje je i wgrywa następny gotowy zestaw:

| zestaw | szablon w NOR | MAC | menu |
|---|---|---|---|
| ENV1 | `0xbc000` | `00:03:91:12:10:11` | jak wyżej |
| ENV2 | `0xb4000` | `00:03:91:12:22:22` | `HDD1`, `HDD2`, `USH1`–`USH3`, `ENV3`, `Fb-uboot`, `n-HYPERION`, `n-Fbox`, `UPDT` |
| ENV3 | `0xb8000` | `00:03:91:12:23:33` | `HDD1`, `HDD2`, `USH1`–`USH3`, `ENV1`, `n-NEbula`, `n-HYPERION`, `n-Fbox`, `UPDT` |

Kolejność jest w kółko: ENV1 → ENV2 → ENV3 → ENV1. Freebox ma swoje środowiska pod
`0x40000`–`0x5c000` (menu `USbA`, `USHb`, `Hdd1`–`Hdd3`, `NFS`, `Nand`, `MAC1`–`MAC3`,
`u-b4`; MAC-i `00:03:91:85:01:01`, `…85:02:02`, `…85:03:33`).

**Te same MAC-i mają wszystkie boxy z tym pakietem.** Dwa nBoxy w jednej sieci na
tym samym zestawie dostaną ten sam adres — trzeba przełączyć jednemu zestaw ENV albo
ustawić MAC w systemie (część obrazów i tak nadpisuje MAC z u-boota).

Ciekawostka dla piszących własne narzędzia: CRC szablonów ENV2/ENV3 jest policzone
tak, jak będzie pod `0x60000` — 16 KB danych dopełnione `0xff` do 64 KB — więc
sprawdzanie CRC wprost na szablonie się nie zgadza.

## Odczyt z Linuksa

Standardowe jądra (Freebox, GraterliaOS) nie widzą NOR-a. Repozytorium
[nbox-sh4](https://github.com/kofec/nbox-sh4) ma łatkę `nbox_nor_ro.patch`, która
dodaje NOR jako `/dev/mtd2` **tylko do odczytu** (zapis i blokadę OTP też odrzuca),
oraz:

- **menu startowe** — wtyczka **nBox kopia** (Menu → Ustawienia → System → nBox
  kopia → „Menu startowe u-boota”) pokazuje pozycje aktywnego środowiska z opisem
  jak w tabeli wyżej;
- **`fw_printenv`** — wystarczy `/etc/fw_env.config` z linią
  `/dev/mtd2 0x60000 0x10000 0x10000` (offset sprawdź na swoim zrzucie);
- **zrzut** — `cat /dev/mtd2 > /hdd/nor.bin`.

Środowisko zmieniaj z u-boota (konsola szeregowa albo `UPDT`), nie z Linuksa.

## Numer egzemplarza

nBox nie ma numeru seryjnego dostępnego z systemu: `/proc/stb/info` jest wspólne,
a MAC-i pochodzą z szablonów. Unikalny jest **fabryczny 64-bitowy rejestr OTP kości
NOR**, zapisany i zablokowany przez producenta kości. Program `nor_otp` (pakiet
`nbox-nor-otp`, wymaga jądra z łatką) wypisuje go jako `fabryczny: <16 znaków hex>`.
Numer zmienia się tylko przy wymianie kości NOR.

Wtyczka nBox kopia używa go do pliku `/root/nbox_HW_<numer>.txt` z historią napraw
(np. wymiana kondensatorów) — ekran „Sprzęt: numer boxa i historia napraw”.
