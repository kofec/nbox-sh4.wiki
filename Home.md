# nBox ADB 5800 — wiki

Notatki o dekoderach **nBox ADB 5800** (STi7100, sh4, 128 MB RAM, 64 MB NAND)
i o obrazach enigmy, które da się na nie wgrać. Uzupełnia repozytorium
[nbox-sh4](https://github.com/kofec/nbox-sh4) (moduły jądra, wtyczki, toolchain).

*English: notes on ADB 5800 (nBox) set-top boxes and the Enigma2 firmware images
available online — what each image contains and how they differ. Pages are in
Polish; tables should be readable with a translator.*

## Strony

- [[Obrazy nBox|Obrazy-nBox]] — porównanie obrazów dostępnych w internecie:
  jądro, wersja enigmy, Python, wtyczki, softcamy, pułapki
- [[Freebox E2 8.6|Freebox-E2-8.6]] — cztery warianty „OpenPLi 8.6”
  (sat-mar 2015, jacektorun.pl 2016, sat-mar 2017, sat-mar 2019)
- [[GraterliaOS]] — obraz Graterlii (OpenPLi 2016, Python 2.7, feed opkg)
- [[Jak rozpoznać obraz na boxie|Jak-rozpoznac-obraz]] — kilka komend przez
  telnet/SSH, które mówią, co siedzi w NAND
- [[U-boot i NOR|U-boot-i-NOR]] — dwa u-booty (Freebox, B4Team), menu startowe,
  zestawy ENV z powtarzającymi się MAC-ami, numer egzemplarza z kości NOR
- [[Kondensatory i przycinanie obrazu|Kondensatory]] — które kondensatory wymienić
  przy przycinaniu i kwadratach na obrazie, wg jacektorun.pl i forów, ze źródłami

## Modele

Wariant płyty podaje `/proc/boxtype` (moduł `boxtype.ko`). Skrypt startowy
Freeboxa ładuje dla nich różne moduły:

| `/proc/boxtype` | moduł tunerów | inne różnice w `rcS` |
|---|---|---|
| `BSKA` | `fe-core-bska.ko` | `front_bska.ko` przy wyłączonym VFD |
| `BXZB` | `fe-core-bska.ko` | zamienione `frontend1`/`frontend2` (DVB-T), `avs.ko type=bxzb`, `smartcard.ko type=bxzb` |
| `BSLA` | `fe-core-bsla.ko` (komentarz: 2 tunery) | `stmdvb.ko ptihal=1` |
| `BZZB` | `fe-core-bzzb.ko` (komentarz: 2 tunery) | `stmdvb.ko tsinmode=1 ptihal=1` |

Wszystkie opisane obrazy obsługują te cztery wersje jednym skryptem startowym.
