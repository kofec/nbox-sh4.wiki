# Kondensatory, przycinanie i kwadraty na obrazie

Objaw: obraz co jakiś czas na chwilę staje albo rozsypuje się na duże kwadraty
(makrobloki), tak jakby sygnał z satelity był słaby, choć antena jest w porządku.
Na forach najczęściej winne są wyschnięte kondensatory elektrolityczne w zasilaniu
płyty głównej i na głowicy. Taki kondensator traci pojemność, a jego ESR rośnie,
często bez spuchniętego denka.

> **Stan wiedzy.** Ta strona zbiera to, co piszą źródła wymienione niżej, a przy
> każdej pozycji podaje, skąd ona pochodzi. Własnej naprawy opisanej tu jeszcze nie
> ma. Pozycji, których nie znaleźliśmy w żadnym źródle, nie wpisujemy do tabeli
> jako pewnych (patrz [Niepotwierdzone](#niepotwierdzone)).

## Który to model

| `/proc/boxtype` | obudowa | głowica | zasilacz (wg jacektorun.pl) |
|---|---|---|---|
| `BSKA` | biała | jedna, na osobnej pionowej płytce | 12 V, 4,15 A (50 W) |
| `BXZB` | biała | jedna, wlutowana w płytę główną | 12 V, ok. 3 A (ok. 35 W) |
| `BSLA` | czarna | dwie (wyświetlacz VFD) | 60 W |
| `BZZB` | — | dwie, nowsza głowica (unicable) | jak BSLA |

Model sprawdzisz poleceniem `cat /proc/boxtype` albo po otwarciu obudowy.

## Co wymienić

Oznaczenia: **[J]**: [jacektorun.pl, Nbox Enigma2 info](http://www.jacektorun.pl/Nbox_Enigma2_info.html);
**[G]**: [forum Graterlii, „Kondensatory nBox”](https://forum.graterlia.tv/topic/38-kondensatory-nbox/).

### Płyta główna (wszystkie modele)

| Pozycja | Oryginał | Zamiennik | Jak często | Źródło |
|---|---|---|---|---|
| C270, C271, C273 | 470 µF/16 V | 680 µF/16 V albo 470 µF/25 V | często | [J] [G] |
| **C272** | 470 µF/16 V | **koniecznie większy, 680 µF** | często | [J] („ten zalecam większy”) |
| C541 | 1500 µF/16 V (BXZB: 470 µF) | ta sama pojemność (BXZB: 680 µF 8×20) | „zawsze” | [J] [G] |
| C518 | 1000 µF/16 V (BXZB: 470 µF) | ta sama pojemność (BXZB: 680 µF 8×20) | „prawie zawsze” | [J] [G] |
| C539 | — | — | często, w BXZB zawsze | [J] |
| C122 | 1000 µF/16 V | 1000 µF/25 V | rzadko | [G] |

[J] zaleca najlepiej wszystkie cztery C270–C273 na 680 µF.

### Głowica i okolice

| Model | Pozycje | Uwagi | Źródło |
|---|---|---|---|
| BSKA | C95, C96, C97, C113 | **C96: 680 µF zamiast 470 µF**; wartości pozostałych strona nie podaje | [J] |
| BSLA | C95, C96, C97, C113, C153, C154, często C137, C152 | C96 jak w BSKA | [J] |
| BZZB | C293 (1000 µF, warto większy), często C5, C294 | autor testował 1000 µF w większej obudowie albo 1500 µF | [J] |
| BXZB | CA97 obok głowicy na płycie | zalecany większy | [J] |
| BZZB | C70, C71 (100 µF) przy pamięciach RAM | — | [J] |

### Jakie kondensatory kupić

- 105 °C, low-ESR, o długiej żywotności. Na forach pojawiają się Jamicon WL i Samxon GT
  (10 000 h) [G]; równie dobre są Panasonic FR/FM, Nichicon HE/HW, Rubycon ZLH.
- [J]: 680 µF/16 V 10×16 mm, 470 µF/25 V 10×16 mm albo 680 µF/16 V 8×20 mm. Na głowicę
  mogą być niższe, np. 470 µF/16 V 10×13 mm.
- **W BXZB tylko średnica 8 mm** (680 µF 8×20), bo 10 mm się nie mieści [J].
- Wyższe napięcie (25 V zamiast 16 V) daje zapas; pojemność zostaw jak w oryginale,
  chyba że źródło każe dać większą (C272, C96) [G].
- Wygląd kondensatora nic nie mówi. Bez miernika ESR wymieniaj cały zestaw
  ([elektroda.pl](https://www.elektroda.pl/rtvforum/topic3662024.html)).

## Zasilacz

- Zużyty zasilacz przerzuca filtrowanie na kondensatory płyty, które przez to
  szybciej się starzeją; wadliwy potrafi też zniszczyć nowe kondensatory [G].
- Na forum część osób zaleca od razu nowy zasilacz, inni zostawiają 60 W z nowego
  nBoxa [G]. Komuś zacinanie przy nagrywaniu ustąpiło po samej wymianie zasilacza
  ([elektroda.pl, wyszukiwanie „zasilacz nbox”](https://poszukaj.elektroda.pl/szukaj,zasilacz-nbox.html)).
- Najprostszy test przed lutowaniem: podłącz na próbę inny, pewny zasilacz 12 V
  o wydajności co najmniej takiej jak w tabeli modeli.

## Inne przyczyny podobnych objawów

| Objaw | Możliwa przyczyna | Jak sprawdzić |
|---|---|---|
| kwadraty, BER rośnie w chwili zakłóceń | kondensatory, zasilacz, **albo tor antenowy** (wtyk F, LNB, przełącznik, woda w kablu) | ten sam kabel i transponder na innym boxie: jeśli tam też sypie, winna jest antena |
| obraz stoi kilka sekund bez kwadratów, sygnał stabilny | opóźnione ECM (karta, sieć, serwer oscama) | log oscama w chwili zatrzymania [G] |
| zamulanie, zawieszenia | pełny NAND (picony, EPG, wtyczki) | `df` na `/`; zostaw kilkanaście MB wolnego miejsca |
| zwis przy odtwarzaniu z dysku | kondensator 100 µF/16 V przy złączu SATA | [elektroda.pl, wyszukiwanie „nbox kondensator”](https://poszukaj.elektroda.pl/szukaj,nbox-kondensator.html) |
| HD znika, SD działa | uszkodzony tor (np. woda w kablu) albo po częściowej wymianie kondensatorów | [G] |

**BER w enigmie na nBoxie nie musi być 0.** Surowy licznik zależy od transpondera:
na zdrowym torze przy SNR 99% widzieliśmy wartości 5–10. Porównuj BER w chwili
przycięcia z BER na tym samym transponderze w spokojnym okresie albo na innym boxie.

## Niepotwierdzone

Te pozycje podał inny asystent AI, ale nie znaleźliśmy ich w żadnym z wymienionych
źródeł. Zanim cokolwiek z tej listy wylutujesz, sprawdź na płycie i na forum:

- **C100, C382** (100 µF) jako kondensatory przy RAM w białym nBoxie. [J] podaje
  kondensatory przy RAM tylko dla BZZB (C70, C71).
- **C112** na głowicy BSKA.
- Wartości **C95, C97 = 1000 µF** i **C113 = 470 µF** na głowicy BSKA. [G] mówi tylko
  ogólnie o dwóch 1000 µF „pod głowicą”.
- Twierdzenie, że C270–C273 zasilają przetwornicę 13/18 V konwertera.
- Rozdzielenie objawów, że głowica daje kwadraty, a RAM zatrzymanie obrazu bez
  kwadratów. Brzmi rozsądnie, ale źródło tego nie mówi.

## Przy lutowaniu

- Odłącz zasilacz od boxa i od gniazdka.
- Płyta jest wielowarstwowa. Nie wyciągaj nóżek na siłę, bo wyrwiesz metalizację
  otworu. Najpierw podgrzej i odessij cynę.
- Biały pasek na obudowie kondensatora to minus.
- Zapisz, co wymieniłeś. Wtyczka nBox kopia trzyma historię napraw w
  `/root/nbox_HW_<numer>.txt` (numer egzemplarza, patrz [[U-boot i NOR|U-boot-i-NOR]]).

## Źródła

- [jacektorun.pl: Nbox Enigma2 info](http://www.jacektorun.pl/Nbox_Enigma2_info.html):
  listy kondensatorów na płytę i głowice, modele, zasilacze (strona archiwalna, 07.2024).
- [jacektorun.pl: Opisy i oprogramowania](http://www.jacektorun.pl/Opisy_i_oprogramowania.html):
  zalecane typy i rozmiary kondensatorów.
- [Forum Graterlii: Kondensatory nBox](https://forum.graterlia.tv/topic/38-kondensatory-nbox/):
  lista C270–C273, C541, C122, C518 (post mickey, 25.10.2015), typy, zasilacz.
- [elektroda.pl: Nbox 5800 BXZB zacina obraz](https://www.elektroda.pl/rtvforum/topic3662024.html).
- [elektroda.pl: nbox piszczenie i restartowanie](https://www.elektroda.pl/rtvforum/topic3412548.html):
  najpierw napięcia i kondensatory w torze zasilania.
- Analiza Gemini (2026-11): zgodna ze źródłami w pozycjach płyty głównej i głowic.
  Pozycje bez potwierdzenia trafiły do sekcji wyżej.
