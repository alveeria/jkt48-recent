# jkt48-recent

[AUTO] Riwayat live member JKT48 di **IDN Live** dan **SHOWROOM**, dipantau oleh program di GitHub Actions dengan jeda 30 detik setelah tiap siklus polling.
Data publik, bebas dipakai. Terakhir diperbarui: 3 Des 2026, 22.04 WIB.

## Interval pembaruan

- **Polling API:** jeda 30 detik setelah siklus selesai; interval aktual ditambah waktu request/proses.
- **Publikasi JSON dan README:** commit/push ke GitHub sekitar tiap 5 menit, bukan tiap 30 detik. Cache GitHub Raw dapat menambah keterlambatan.
- **Jadwal workflow:** tiap jam pada menit ke-7; satu job polling berjalan sekitar 5 jam 40 menit. Job tidak berjalan bersamaan. Jadwal GitHub bisa terlambat sehingga pemantauan tidak dijamin tanpa jeda.
- **Rate limit/error:** request polling ke origin yang mengembalikan HTTP 429/5xx atau error jaringan ditunda secara eksponensial (30 detik hingga 5 menit). Header Retry-After dihormati jika meminta waktu lebih lama. Platform lain tetap dipoll; request yang sudah berjalan bisa tetap selesai. Backoff ini tidak mengatur koneksi chat IDN yang memiliki retry terpisah.
- Batas kuota resmi IDN/SHOWROOM belum diketahui; interval 30 detik bukan jaminan bebas rate limit.

## Pakai datanya

| File | Isi |
|---|---|
| [`data/live.json`](https://raw.githubusercontent.com/alveeria/jkt48-recent/main/data/live.json) | Yang sedang live sekarang |
| [`data/recent/latest.json`](https://raw.githubusercontent.com/alveeria/jkt48-recent/main/data/recent/latest.json) | Live selesai dalam bulan UTC berjalan |
| `data/recent/YYYY-MM.json` | Arsip bulan UTC berjalan, contoh [`2026-12.json`](https://raw.githubusercontent.com/alveeria/jkt48-recent/main/data/recent/2026-12.json) |

```js
const recent = await fetch("https://raw.githubusercontent.com/alveeria/jkt48-recent/main/data/recent/latest.json").then((r) => r.json());
```

Field tiap live: `id` (`idn:alveeria-N` / `showroom:alveeria-N`), `source_id` (ID asli platform), `platform` (`idn` | `showroom`), `member { name, username, avatar }`, `title`, `url`, `image`,
`started_at`, `ended_at`, `duration_minutes`, `peak_viewers`, `last_viewers`.
Khusus SHOWROOM: `gifts` (gift berbayar), `gift_points`, `stars` (gift gratis), `comments`, `unique_gifters`,
`gift_breakdown` (nama gift → jumlah), `top_gifters` (peringkat stage).
Khusus IDN Live (dari chat live): `comments`, `gifts`, `gift_gold`, `gift_points`, `gift_breakdown`, `unique_gifters`,
`top_gifters` (dihitung dari gift yang terdengar selama live).
Semua live: `viewer_series` (`[menit sejak mulai, penonton]`, satu sampel per menit).

### Estimasi nilai gift

Jika statistik tersedia, `estimated_gift_value_idr` berisi estimasi nilai gift dalam rupiah, `gift_rate_idr` rate per unit, dan `gift_value_basis` adalah `gold` (IDN) atau `paid_points` (SHOWROOM).

- IDN: `gift_gold × 2500` (bukan `gift_points`).
- SHOWROOM: `gift_points × 114.26`, hanya gift berbayar; gift gratis/star tidak dikonversi.
- Rate ini asumsi referensi dari [contoh IDN](https://48live.my.id/recent/125470651794648686) dan [contoh SHOWROOM](https://48live.my.id/recent/1794067713510064), bukan harga resmi atau kurs terkini. Rate aktual bisa berbeda antar sesi/paket pembelian.
- Ini **bukan pendapatan bersih member**. Hanya menghitung gift yang berhasil dicatat bot, yang bisa tidak lengkap. Data historis tanpa statistik tidak dianggap nol.
- Rate bisa diatur lewat environment `IDN_GOLD_RATE_IDR` dan `SHOWROOM_POINT_RATE_IDR`; rate tersimpan pada arsip agar asumsi hitungnya jelas.


## Sedang live

| Member | Platform | Caption | Mulai (WIB) | Penonton |
|---|---|---|---|---|
| Ribka | IDN Live | P | 3 Des 2026, 20.57 | 10.266 |
| Levi | IDN Live | hai | 3 Des 2026, 21.00 | 8.293 |
| Sona | IDN Live | eh muncul lagi | 3 Des 2026, 21.04 | 4.289 |
| Erine | IDN Live | hai | 3 Des 2026, 21.07 | 13.965 |
| Lulu | IDN Live | mlm | 3 Des 2026, 21.12 | 6.030 |
| Carissa | IDN Live | Poni reveal 🤭✌🏻 | 3 Des 2026, 21.14 | 2.453 |
| Anindya | IDN Live | hlo | 3 Des 2026, 21.35 | 2.819 |
| Jemima | IDN Live | Ayo ngobrol bareng! | 3 Des 2026, 21.52 | 1.403 |
| Gita | IDN Live | Gits | 3 Des 2026, 21.52 | 2.451 |
| Greesel | IDN Live | helow | 3 Des 2026, 21.54 | 1.939 |
| Marsha | IDN Live | Haiiiuuu | 3 Des 2026, 21.55 | 1.991 |
| Olla | IDN Live | Ayo ngobrol bareng! | 3 Des 2026, 21.56 | 1.653 |
| Gracie | IDN Live | hiii | 3 Des 2026, 21.59 | 577 |
| Ekin | IDN Live | Sama Rilly dan kakak2 | 3 Des 2026, 22.00 | 714 |
| Rilly | IDN Live | Laipuuuuu | 3 Des 2026, 22.01 | 92 |

## Live terakhir — Des 2026

| Member | Platform | Caption | Mulai (WIB) | Durasi | Penonton puncak | Gift | Gold / Poin | Star | Komentar |
|---|---|---|---|---|---|---|---|---|---|
| Anindya | IDN Live | hlo | 3 Des 2026, 21.30 | 2m | 111 | 0 | — | — | 0 |
| Raisha | IDN Live | Ayo ngobrol bareng! | 3 Des 2026, 20.57 | 65m | 6.882 | 0 | — | — | 0 |
| Jazzy | IDN Live | oi | 3 Des 2026, 20.52 | 67m | 4.751 | 0 | — | — | 0 |
| Fera | IDN Live | Ayo masuk | 3 Des 2026, 20.50 | 20m | 1.078 | 0 | — | — | 0 |
| Lana | IDN Live | Haii | 3 Des 2026, 20.09 | 71m | 7.048 | 0 | — | — | 0 |
| Rara | IDN Live | Hai hai | 3 Des 2026, 19.40 | 65m | 2.803 | 0 | — | — | 0 |
| Fritzy | IDN Live | packing bwangg | 3 Des 2026, 19.35 | 66m | 6.133 | 0 | — | — | 0 |
| Maira | IDN Live | Ayo ngobrol bareng! | 3 Des 2026, 19.05 | 82m | 3.753 | 0 | — | — | 0 |
| Fera | IDN Live | Ayo masuk | 3 Des 2026, 19.02 | 97m | 4.661 | 0 | — | — | 0 |
| Maxine | IDN Live | haai | 3 Des 2026, 19.01 | 79m | 4.055 | 0 | — | — | 0 |
| JKT48 | IDN Live | Cara Meminum Ramune - 2026/12/03 | 3 Des 2026, 18.43 | 149m | 1.113 | 0 | — | — | 0 |
| Elin | IDN Live | Hai | 3 Des 2026, 18.12 | 71m | 3.990 | 0 | — | — | 0 |
| Kathrina | IDN Live | wup | 3 Des 2026, 18.00 | 63m | 7.824 | 0 | — | — | 0 |
| Danella | IDN Live | Ayo ngobrol bareng! | 3 Des 2026, 18.00 | 62m | 3.626 | 0 | — | — | 0 |
| Daisy | IDN Live | Hi | 3 Des 2026, 18.00 | 62m | 4.704 | 0 | — | — | 0 |
| Elin | IDN Live | Hai | 2 Des 2026, 21.09 | 22m | 1.320 | 0 | — | — | 0 |
| Marsha | IDN Live | Plisss | 2 Des 2026, 20.19 | 43m | 11.387 | 0 | — | — | 0 |
| Giaa | IDN Live | p  | 2 Des 2026, 20.02 | 37m | 2.789 | 0 | — | — | 0 |
| Anindya | IDN Live | hlo | 2 Des 2026, 19.49 | 61m | 8.167 | 0 | — | — | 0 |
| Fritzy | IDN Live | fomo | 2 Des 2026, 19.44 | 62m | 8.616 | 0 | — | — | 0 |
| Ribka | IDN Live | P | 2 Des 2026, 19.41 | 31m | 5.643 | 0 | — | — | 0 |
| Indah | IDN Live | Ayo ngobrol bareng! | 2 Des 2026, 19.40 | 33m | 5.870 | 0 | — | — | 0 |
| Ekin | IDN Live | sm kak intann | 2 Des 2026, 19.12 | 68m | 10.904 | 0 | — | — | 0 |
| Delynn | IDN Live | HAI | 2 Des 2026, 19.12 | 132m | 17.352 | 0 | — | — | 0 |
| Intan | IDN Live | lg sm ekiinn | 2 Des 2026, 19.12 | 69m | 9.521 | 0 | — | — | 0 |
| JKT48 | IDN Live | KIRA-KIRA GIRLS - 2026/12/02 | 2 Des 2026, 18.43 | 168m | 1.162 | 0 | — | — | 0 |
| Lulu | IDN Live | hii | 2 Des 2026, 18.42 | 26m | 3.321 | 0 | — | — | 0 |
| Levi | IDN Live | hai | 2 Des 2026, 18.40 | 32m | 6.139 | 0 | — | — | 0 |
| Delynn | IDN Live | HAI | 2 Des 2026, 18.38 | 30m | 10.490 | 0 | — | — | 0 |
| Lulu | IDN Live | hii | 2 Des 2026, 18.38 | 0m | 1 | 0 | — | — | 0 |
| Indah | IDN Live | Ayo ngobrol bareng! | 2 Des 2026, 18.36 | 32m | 7.768 | 0 | — | — | 0 |
| Lia | IDN Live | Ayo ngobrol bareng! | 2 Des 2026, 18.02 | 61m | 6.835 | 0 | — | — | 0 |
| Ella | IDN Live | yey | 2 Des 2026, 18.02 | 61m | 10.454 | 0 | — | — | 0 |
| Ribka | IDN Live | P | 2 Des 2026, 17.59 | 36m | 6.500 | 0 | — | — | 0 |
| Michie | IDN Live | hi | 2 Des 2026, 17.54 | 60m | 15.375 | 0 | — | — | 0 |
| Lily | IDN Live | Haii makan | 2 Des 2026, 17.53 | 37m | 10.459 | 0 | — | — | 0 |
| Aralie | IDN Live | absen dulu  | 2 Des 2026, 17.29 | 64m | 12.907 | 0 | — | — | 0 |
| Erine | IDN Live | hai | 2 Des 2026, 17.29 | 64m | 16.291 | 0 | — | — | 0 |
| Olla | IDN Live | Ayo ngobrol bareng! | 2 Des 2026, 17.27 | 66m | 8.009 | 0 | — | — | 0 |
| Greesel | IDN Live | helow | 2 Des 2026, 17.26 | 65m | 10.324 | 0 | — | — | 0 |

## Lisensi

Kode proyek ini menggunakan [MIT License](LICENSE). Lisensi ini tidak memberikan hak atas konten pihak ketiga, termasuk foto, video, merek, dan konten dari platform sumber.

---
Sumber: endpoint publik `api.idn.app/graphql` dan `showroom-live.com/api`. Proyek fans, tidak berafiliasi dengan JKT48, IDN, atau SHOWROOM.
