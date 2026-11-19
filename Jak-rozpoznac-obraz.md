# Jak rozpoznać obraz na boxie

Telnet (`root`, na Freeboxie zwykle bez hasła) albo SSH na Graterli.

```sh
uname -r                          # 2.6.32.59_stm24_0211 = jacektorun 2016, 2.6.32.61_stm24_0217 = reszta
cat /proc/version                 # data builda: "Thu Jun 4 16:15:57 CEST 2015" = Freebox 2017/2019, 2016 = Graterlia
cat /etc/image-version            # version=0860201406250000 = Freebox 8.6
cat /etc/release 2>/dev/null      # "Graterlia OS"
cat /proc/boxtype                 # BSKA / BSLA / BXZB / BZZB
ls /var/bin                       # softcamy — zestaw zdradza składankę
ls /usr/lib/enigma2/python/Plugins/Extensions
md5sum /usr/local/bin/enigma2 /usr/bin/enigma2 2>/dev/null
```

| znak rozpoznawczy | obraz |
|---|---|
| `/usr/local/bin/enigma2` md5 `db7fe4a518de7a11984bd72772cf9d1c` | Freebox 8.6 (wszystkie trzy) |
| jądro `0211`, w `/var/bin` gbox / sbox / mgcamd 1.38 | jacektorun.pl 2016 |
| `oscam11281`, `oscam-svn11390`, Rango w SystemPlugins | sat-mar 2017 |
| `oscam_11431`, SystemBackup, CronManager, `ifconfig eth0 hw ether 00:03:91:92:93:75` w `rcS` | sat-mar 2019 |
| `opkg list-installed \| grep graterlia`, `/etc/init.d/gstm` | GraterliaOS |

Dokładniej: zebrać sumy wszystkich plików i porównać z rozpakowanym obrazem.

```sh
find / -xdev -type f | grep -v '^/hdd' | xargs md5sum > /hdd/md5_box.txt
```

Box sprzedany jako „OpenPLi 8.6” to prawie zawsze Freebox z jedną z tych
składanek, często z doinstalowanymi później nowszymi oscamami i listami
kanałów. Przy porównaniu różnice w `etc/enigma2`, piconach i
`var/keys` są normalne — liczy się zgodność binarek i modułów.
