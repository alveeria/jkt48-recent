# jkt48-recent

[AUTO] Riwayat live member JKT48 di **IDN Live** dan **SHOWROOM**, dipantau oleh program di GitHub Actions dengan jeda 30 detik setelah tiap siklus polling.
Data publik, bebas dipakai. Terakhir diperbarui: 21 Des 2026, 00.26 WIB.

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
| Jessi | IDN Live | sby | 20 Des 2026, 23.47 | 7.696 |
| Indah | IDN Live | Ayo ngobrol bareng! | 20 Des 2026, 23.48 | 7.958 |
| Gita | IDN Live | Gits | 20 Des 2026, 23.48 | 7.921 |
| Lulu | IDN Live | hii | 20 Des 2026, 23.49 | 6.256 |
| Olla | IDN Live | Ayo ngobrol bareng! | 20 Des 2026, 23.50 | 6.156 |
| Daisy | IDN Live | Hellowww | 20 Des 2026, 23.57 | 2.647 |
| Danella | IDN Live | Ayo ngobrol bareng! | 20 Des 2026, 23.59 | 2.633 |
| Anindya | IDN Live | hlo | 21 Des 2026, 00.00 | 3.642 |
| Cynthia | IDN Live | Ayo ngobrol bareng! | 21 Des 2026, 00.01 | 3.315 |
| Raisha | IDN Live | Ayo ngobrol bareng! | 21 Des 2026, 00.03 | 2.667 |
| Nayla | IDN Live | Hai | 21 Des 2026, 00.04 | 2.592 |
| Lia | IDN Live | Ayo ngobrol bareng! | 21 Des 2026, 00.15 | 1.050 |

## Live terakhir — Des 2026

| Member | Platform | Caption | Mulai (WIB) | Durasi | Penonton puncak | Gift | Gold / Poin | Star | Komentar |
|---|---|---|---|---|---|---|---|---|---|
| Olla | IDN Live | Ayo ngobrol bareng! | 20 Des 2026, 23.47 | 2m | 231 | 0 | — | — | 0 |
| JKT48 | IDN Live | AYO SENYUMLAH \| 15th Anniversary Concert | 19 Des 2026, 18.00 | 284m | 30.334 | 0 | — | — | 0 |
| Olla | IDN Live | Ayo ngobrol bareng! | 18 Des 2026, 09.01 | 41m | 4.515 | 0 | — | — | 0 |
| Jessi | IDN Live | sby | 18 Des 2026, 08.39 | 62m | 7.197 | 0 | — | — | 0 |
| Indah | IDN Live | Ayo ngobrol bareng! | 18 Des 2026, 07.52 | 32m | 4.159 | 0 | — | — | 0 |
| Maxine | IDN Live | piye kabare | 17 Des 2026, 19.08 | 38m | 3.148 | 0 | — | — | 0 |
| Oniel | IDN Live | sebelum vc😚 | 17 Des 2026, 19.07 | 32m | 6.817 | 0 | — | — | 0 |
| Marsha | IDN Live | Ayo ngobrol bareng! | 17 Des 2026, 19.07 | 32m | 8.897 | 0 | — | — | 0 |
| Ralyne | IDN Live | HAIII | 17 Des 2026, 19.02 | 42m | 3.965 | 0 | — | — | 0 |
| Rara | IDN Live | Hallo | 17 Des 2026, 19.01 | 39m | 2.418 | 0 | — | — | 0 |
| Bella | IDN Live | Hellooo | 17 Des 2026, 19.01 | 62m | 8.076 | 0 | — | — | 0 |
| Carissa | IDN Live | Sama fera best 👍🏻 | 17 Des 2026, 19.01 | 40m | 4.158 | 0 | — | — | 0 |
| Fera | IDN Live | Ayo masuk | 17 Des 2026, 19.00 | 36m | 2.807 | 0 | — | — | 0 |
| Fiony | SHOWROOM |  | 17 Des 2026, 18.56 | 79m | 17.961 | 4.179 | 64.341 | 3.515 | 6.405 |
| Fahira | IDN Live | Siapa yaah? | 17 Des 2026, 18.23 | 77m | 9.475 | 0 | — | — | 0 |
| Heidi | IDN Live | hii | 17 Des 2026, 18.23 | 75m | 7.339 | 0 | — | — | 0 |
| Sona | IDN Live | haii | 17 Des 2026, 18.22 | 33m | 2.911 | 0 | — | — | 0 |
| Jazzy | IDN Live | ini jeji | 17 Des 2026, 18.20 | 39m | 3.632 | 0 | — | — | 0 |
| Mikaela | IDN Live | Ayo ngobrol bareng! | 17 Des 2026, 18.16 | 41m | 3.780 | 0 | — | — | 0 |
| Giaa | IDN Live | p | 17 Des 2026, 18.15 | 38m | 2.318 | 0 | — | — | 0 |
| Jemima | IDN Live | Ayo ngobrol bareng! | 17 Des 2026, 18.11 | 44m | 5.704 | 0 | — | — | 0 |
| Rilly | IDN Live | YAUR | 17 Des 2026, 18.11 | 44m | 3.815 | 0 | — | — | 0 |
| Ekin | IDN Live | hai hai | 17 Des 2026, 18.11 | 45m | 7.942 | 0 | — | — | 0 |
| Intan | IDN Live | yu temenin JERI | 17 Des 2026, 18.11 | 45m | 7.358 | 0 | — | — | 0 |
| Erine | IDN Live | hai | 17 Des 2026, 17.55 | 31m | 11.005 | 0 | — | — | 0 |
| Lulu | IDN Live | hii | 17 Des 2026, 17.55 | 66m | 7.906 | 0 | — | — | 0 |
| Raisha | IDN Live | Ayo ngobrol bareng! | 17 Des 2026, 17.54 | 66m | 7.840 | 0 | — | — | 0 |
| Erine | IDN Live | hai | 17 Des 2026, 17.53 | 0m | 0 | 0 | — | — | 0 |
| Lyn | IDN Live | hi | 17 Des 2026, 17.51 | 69m | 8.314 | 0 | — | — | 0 |
| Trisha | IDN Live | haai | 17 Des 2026, 17.51 | 72m | 20.814 | 0 | — | — | 0 |
| Aralie | IDN Live | absen dulu  | 17 Des 2026, 17.50 | 35m | 9.132 | 0 | — | — | 0 |
| Levi | IDN Live | hai | 17 Des 2026, 17.50 | 36m | 6.383 | 0 | — | — | 0 |
| Ribka | IDN Live | Ayo ngobrol bareng! | 17 Des 2026, 17.50 | 37m | 6.749 | 0 | — | — | 0 |
| Cynthia | IDN Live | Ayo ngobrol bareng! | 17 Des 2026, 17.48 | 33m | 5.907 | 0 | — | — | 0 |
| Christy | IDN Live | Wedeh | 17 Des 2026, 17.45 | 72m | 25.508 | 0 | — | — | 0 |
| Muthe | IDN Live | Hi | 17 Des 2026, 17.44 | 75m | 14.841 | 0 | — | — | 0 |
| Delynn | IDN Live | h hai | 17 Des 2026, 17.43 | 85m | 31.109 | 0 | — | — | 0 |
| Lyn | IDN Live | hi | 17 Des 2026, 17.43 | 5m | 1.347 | 0 | — | — | 0 |
| Olla | IDN Live | Ayo ngobrol bareng! | 17 Des 2026, 17.43 | 76m | 16.614 | 0 | — | — | 0 |
| Elin | IDN Live | Hai | 17 Des 2026, 17.34 | 80m | 10.513 | 0 | — | — | 0 |

## Lisensi

Kode proyek ini menggunakan [MIT License](LICENSE). Lisensi ini tidak memberikan hak atas konten pihak ketiga, termasuk foto, video, merek, dan konten dari platform sumber.

---
Sumber: endpoint publik `api.idn.app/graphql` dan `showroom-live.com/api`. Proyek fans, tidak berafiliasi dengan JKT48, IDN, atau SHOWROOM.
