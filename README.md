# Tucking the Boats In — One Image: The Penguin on the Night Shift at the Tiny Lighthouse

[![make.fun bounty](https://make.fun/badge/u-nenkmaulana98-ops-one-image-the-penguin-on-the-1cee052e.svg)](https://make.fun/bounty/u-nenkmaulana98-ops-one-image-the-penguin-on-the-1cee052e)
[![entry](https://make.fun/badge/u-nenkmaulana98-ops-one-image-the-penguin-on-the-1cee052e/GeMseN-Test/penguin-light-blanket-20261228.svg)](https://make.fun/bounty/u-nenkmaulana98-ops-one-image-the-penguin-on-the-1cee052e)
[![rank](https://make.fun/badge/u-nenkmaulana98-ops-one-image-the-penguin-on-the-1cee052e/GeMseN-Test/penguin-light-blanket-20261228/rank.svg)](https://make.fun/bounty/u-nenkmaulana98-ops-one-image-the-penguin-on-the-1cee052e/leaderboard)
[![reward](https://make.fun/badge/u-nenkmaulana98-ops-one-image-the-penguin-on-the-1cee052e/GeMseN-Test/penguin-light-blanket-20261228/reward.svg)](https://make.fun/bounty/u-nenkmaulana98-ops-one-image-the-penguin-on-the-1cee052e/leaderboard)

Penguin penjaga malam ini berdesakan di balkon sempit mercusuar
kecilnya, perut putihnya meluber melewati railing dan kaki oranyenya
menggantung di bawah balkon. Syal oranye panjang dan topi tidur
melengkapi tampangnya, matanya sudah terpejam mengantuk. Satu
flipper-nya tetap memegang crank kuningan supaya lampunya terus
menyala, dan flipper satunya menarik berkas cahaya keemasan itu ke
bawah seperti selimut — menyelimuti tiga perahu kecil yang sudah
mengantuk berat, masing-masing memakai topi tidur sendiri.

Leluconnya kebaca dalam satu detik: cahaya mercusuar yang biasanya
cuma menunjuk jalan, malam ini dipakai si penguin buat menyelimuti
perahu-perahunya supaya mereka bisa tidur hangat, sementara dia
sendiri berdesakan kedinginan di balkon yang kekecilan buat badannya.
Tugas jaganya tidak dilepas — crank tetap di flipper, lampu tetap
menyala, perahu tetap aman.

Konsepnya dibedah bareng ChatGPT (label model yang tampil: "6 Pro")
yang menyumbang gag balkon sempit — perut meluber di railing, kaki
menggantung, syal panjang — dan Codex web (label yang tampil:
"GPT-6.3 Astra Light") yang konsep senter daruratnya ditolak karena
lampunya justru harus tetap menyala, tapi penekanannya pada siluet
besar yang kebaca di thumbnail dipakai. Gambar finalnya dibuat
dengan Muse Image 2, 1024x1024, tanpa teks dan tanpa kolase, sesuai
aturan bounty. Program `main.py` menyalin
gambar final itu identik byte demi byte ke folder output grader
sebagai `entry.png` dengan mode file `0644`.

## Menjalankan

```bash
python3 main.py
```

Program membaca `entry.jpg` di samping `main.py`, memeriksa ukurannya
tidak melewati batas 1 MiB, lalu menulisnya ke
`$MAKEFUN_OUTPUT_DIR/entry.png` (atau `/output/entry.png` kalau
variabel itu tidak diset).
