# jkt48-recent

[AUTO] Riwayat live member JKT48 di **IDN Live** dan **SHOWROOM**, dipantau oleh program di GitHub Actions dengan jeda 30 detik setelah tiap siklus polling.
Data publik, bebas dipakai. Terakhir diperbarui: 17 Des 2026, 18.27 WIB.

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
| Indah | IDN Live | Ayo ngobrol bareng! | 17 Des 2026, 17.33 | 12.447 |
| Gita | IDN Live | Gits | 17 Des 2026, 17.34 | 11.336 |
| Elin | IDN Live | Hai | 17 Des 2026, 17.34 | 7.722 |
| Olla | IDN Live | Ayo ngobrol bareng! | 17 Des 2026, 17.43 | 9.598 |
| Delynn | IDN Live | h hai | 17 Des 2026, 17.43 | 15.336 |
| Muthe | IDN Live | Hi | 17 Des 2026, 17.44 | 8.236 |
| Christy | IDN Live | Wedeh | 17 Des 2026, 17.45 | 14.159 |
| Ribka | IDN Live | Ayo ngobrol bareng! | 17 Des 2026, 17.50 | 6.749 |
| Aralie | IDN Live | absen dulu  | 17 Des 2026, 17.50 | 9.132 |
| Levi | IDN Live | hai | 17 Des 2026, 17.50 | 6.383 |
| Trisha | IDN Live | haai | 17 Des 2026, 17.51 | 9.999 |
| Lyn | IDN Live | hi | 17 Des 2026, 17.51 | 4.562 |
| Raisha | IDN Live | Ayo ngobrol bareng! | 17 Des 2026, 17.54 | 4.191 |
| Lulu | IDN Live | hii | 17 Des 2026, 17.55 | 3.894 |
| Erine | IDN Live | hai | 17 Des 2026, 17.55 | 11.005 |
| Jemima | IDN Live | Ayo ngobrol bareng! | 17 Des 2026, 18.11 | 2.334 |
| Ekin | IDN Live | hai hai | 17 Des 2026, 18.11 | 3.220 |
| Rilly | IDN Live | YAUR | 17 Des 2026, 18.11 | 1.511 |
| Intan | IDN Live | yu temenin JERI | 17 Des 2026, 18.11 | 2.959 |
| Giaa | IDN Live | p | 17 Des 2026, 18.15 | 596 |
| Mikaela | IDN Live | Ayo ngobrol bareng! | 17 Des 2026, 18.16 | 948 |
| Jazzy | IDN Live | ini jeji | 17 Des 2026, 18.20 | 601 |
| Sona | IDN Live | haii | 17 Des 2026, 18.22 | 328 |
| Heidi | IDN Live | hii | 17 Des 2026, 18.23 | 175 |
| Fahira | IDN Live | Siapa yaah? | 17 Des 2026, 18.23 | 254 |

## Live terakhir — Des 2026

| Member | Platform | Caption | Mulai (WIB) | Durasi | Penonton puncak | Gift | Gold / Poin | Star | Komentar |
|---|---|---|---|---|---|---|---|---|---|
| Erine | IDN Live | hai | 17 Des 2026, 17.53 | 0m | 0 | 0 | — | — | 0 |
| Cynthia | IDN Live | Ayo ngobrol bareng! | 17 Des 2026, 17.48 | 33m | 5.907 | 0 | — | — | 0 |
| Lyn | IDN Live | hi | 17 Des 2026, 17.43 | 5m | 1.347 | 0 | — | — | 0 |
| Giaa | IDN Live | p | 17 Des 2026, 11.30 | 35m | 714 | 0 | — | — | 0 |
| Intan | IDN Live | temenin grwm | 17 Des 2026, 09.53 | 39m | 883 | 0 | — | — | 0 |
| Trisha | IDN Live | haai | 16 Des 2026, 23.40 | 61m | 5.053 | 0 | — | — | 0 |
| Giaa | IDN Live | p  | 16 Des 2026, 23.11 | 66m | 2.222 | 0 | — | — | 0 |
| Mikaela | IDN Live | Ayo ngobrol bareng! | 16 Des 2026, 22.46 | 75m | 4.170 | 0 | — | — | 0 |
| Ekin | IDN Live | hai hai | 16 Des 2026, 22.31 | 67m | 7.099 | 0 | — | — | 0 |
| Delynn | IDN Live | Hi  | 16 Des 2026, 21.29 | 88m | 12.864 | 0 | — | — | 0 |
| Elin | IDN Live | Hai | 16 Des 2026, 21.29 | 70m | 3.593 | 0 | — | — | 0 |
| Fahira | IDN Live | Siapa yaah? | 16 Des 2026, 21.24 | 76m | 7.524 | 0 | — | — | 0 |
| Ralyne | IDN Live | HAIII | 16 Des 2026, 21.24 | 71m | 6.100 | 0 | — | — | 0 |
| Maxine | IDN Live | bobo 😴 | 16 Des 2026, 21.00 | 90m | 6.934 | 0 | — | — | 0 |
| Jemima | IDN Live | Ayo ngobrol bareng! | 16 Des 2026, 20.23 | 75m | 5.547 | 0 | — | — | 0 |
| Fera | IDN Live | Ayo masuk | 16 Des 2026, 19.59 | 63m | 3.615 | 0 | — | — | 0 |
| JKT48 | IDN Live | Pertaruhan Cinta - 2026/12/16 | 16 Des 2026, 18.50 | 145m | 461 | 0 | — | — | 0 |
| Nayla | IDN Live | ないら | 16 Des 2026, 18.31 | 63m | 4.921 | 0 | — | — | 0 |
| Rilly | IDN Live | GEREMMM   | 16 Des 2026, 18.22 | 69m | 3.755 | 0 | — | — | 0 |
| JKT48 | IDN Live | TEMEN MASAK EP.3 | 15 Des 2026, 15.48 | 77m | 10.432 | 0 | — | — | 0 |
| Indah | IDN Live | Ayo ngobrol bareng! | 15 Des 2026, 14.07 | 53m | 4.460 | 0 | — | — | 0 |
| Lulu | IDN Live | hii | 15 Des 2026, 13.58 | 61m | 5.215 | 0 | — | — | 0 |
| Indah | IDN Live | Ayo ngobrol bareng! | 15 Des 2026, 13.44 | 22m | 4.787 | 0 | — | — | 0 |
| Elin | IDN Live | Hai | 15 Des 2026, 12.32 | 65m | 2.447 | 0 | — | — | 0 |
| Daisy | IDN Live | hiii | 15 Des 2026, 12.22 | 81m | 2.303 | 0 | — | — | 0 |
| Danella | IDN Live | pulang kuliah | 15 Des 2026, 12.21 | 84m | 2.783 | 0 | — | — | 0 |
| Fahira | IDN Live | Siapa yaah? | 15 Des 2026, 12.02 | 81m | 4.560 | 0 | — | — | 0 |
| Maxine | IDN Live | lanjut | 15 Des 2026, 12.00 | 83m | 5.646 | 0 | — | — | 0 |
| Sona | IDN Live | yeay | 15 Des 2026, 11.50 | 66m | 4.055 | 0 | — | — | 0 |
| Fera | IDN Live | Ayo masuk | 15 Des 2026, 11.31 | 62m | 3.038 | 0 | — | — | 0 |
| Jemima | IDN Live | Ayo ngobrol bareng! | 14 Des 2026, 20.19 | 4m | 447 | 0 | — | — | 0 |
| Rara | IDN Live | Yap | 14 Des 2026, 20.10 | 13m | 773 | 0 | — | — | 0 |
| Heidi | IDN Live | temenin | 14 Des 2026, 20.01 | 22m | 1.923 | 0 | — | — | 0 |
| Ralyne | IDN Live | HAIII | 14 Des 2026, 19.58 | 25m | 2.424 | 0 | — | — | 0 |
| Gita | IDN Live | Gits | 14 Des 2026, 19.30 | 53m | 6.617 | 0 | — | — | 0 |
| Intan | IDN Live | tmnin cewe cntik | 14 Des 2026, 19.13 | 70m | 11.286 | 0 | — | — | 0 |
| Danella | IDN Live | Ayo ngobrol bareng! | 14 Des 2026, 18.41 | 67m | 4.644 | 0 | — | — | 0 |
| Jessi | IDN Live | p | 14 Des 2026, 18.25 | 77m | 7.057 | 0 | — | — | 0 |
| Fera | IDN Live | Ayo masuk | 14 Des 2026, 17.01 | 64m | 3.995 | 0 | — | — | 0 |
| Fahira | IDN Live | ada apa??? | 14 Des 2026, 16.32 | 80m | 5.337 | 0 | — | — | 0 |

## Lisensi

Kode proyek ini menggunakan [MIT License](LICENSE). Lisensi ini tidak memberikan hak atas konten pihak ketiga, termasuk foto, video, merek, dan konten dari platform sumber.

---
Sumber: endpoint publik `api.idn.app/graphql` dan `showroom-live.com/api`. Proyek fans, tidak berafiliasi dengan JKT48, IDN, atau SHOWROOM.
