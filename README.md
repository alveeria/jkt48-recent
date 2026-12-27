# jkt48-recent

[AUTO] Riwayat live member JKT48 di **IDN Live** dan **SHOWROOM**, dipantau oleh program di GitHub Actions dengan jeda 30 detik setelah tiap siklus polling.
Data publik, bebas dipakai. Terakhir diperbarui: 27 Des 2026, 22.23 WIB.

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
| Fahira | IDN Live | Princess imup | 27 Des 2026, 20.42 | 11.291 |
| Bella | IDN Live | Hellooo | 27 Des 2026, 20.56 | 10.457 |
| Anindya | IDN Live | hlo | 27 Des 2026, 21.00 | 11.296 |
| Lulu | IDN Live | hii | 27 Des 2026, 21.07 | 8.701 |
| Rara | IDN Live | Halllooo | 27 Des 2026, 21.10 | 6.492 |
| Gracie | IDN Live | Ayo ngobrol bareng! | 27 Des 2026, 21.22 | 9.241 |
| Ribka | IDN Live | P | 27 Des 2026, 21.23 | 9.413 |
| Maira | IDN Live | Ayo ngobrol bareng! | 27 Des 2026, 21.42 | 3.701 |
| Carissa | IDN Live | Helloooo 🫰🏻 | 27 Des 2026, 21.30 | 5.379 |
| Heidi | IDN Live | hi | 27 Des 2026, 21.47 | 2.786 |
| Jazzy | IDN Live | ini jeji | 27 Des 2026, 21.58 | 2.005 |
| Virgi | IDN Live | iya | 27 Des 2026, 21.41 | 5.846 |
| Intan | IDN Live | mkn | 27 Des 2026, 21.42 | 7.572 |
| Giaa | IDN Live | p | 27 Des 2026, 22.12 | 511 |
| Cynthia | IDN Live | Ayo ngobrol bareng! | 27 Des 2026, 22.21 | 112 |

## Live terakhir — Des 2026

| Member | Platform | Caption | Mulai (WIB) | Durasi | Penonton puncak | Gift | Gold / Poin | Star | Komentar |
|---|---|---|---|---|---|---|---|---|---|
| Heidi | IDN Live | hi | 27 Des 2026, 21.41 | 5m | 643 | 0 | — | — | 0 |
| Eli | IDN Live | Annyeong | 27 Des 2026, 17.43 | 101m | 5.874 | 0 | — | — | 0 |
| JKT48 | IDN Live | Pajama Drive - 2026/12/27 | 27 Des 2026, 15.47 | 136m | 829 | 0 | — | — | 0 |
| Jessi | IDN Live | grwm | 27 Des 2026, 15.42 | 91m | 5.844 | 0 | — | — | 0 |
| Fera | IDN Live | Ayo masuk | 27 Des 2026, 12.00 | 63m | 2.196 | 0 | — | — | 0 |
| Lulu | IDN Live | mlm | 26 Des 2026, 23.25 | 69m | 4.333 | 0 | — | — | 0 |
| Ribka | IDN Live | P | 26 Des 2026, 22.39 | 95m | 9.964 | 0 | — | — | 0 |
| Daisy | IDN Live | hiii | 26 Des 2026, 22.13 | 32m | 3.424 | 0 | — | — | 0 |
| Trisha | IDN Live | haiii | 26 Des 2026, 22.07 | 99m | 22.272 | 0 | — | — | 0 |
| Cynthia | IDN Live | Ayo ngobrol bareng! | 26 Des 2026, 22.07 | 91m | 11.915 | 0 | — | — | 0 |
| Nayla | IDN Live | Habis main  | 26 Des 2026, 22.06 | 94m | 13.178 | 0 | — | — | 0 |
| Erine | IDN Live | hai | 26 Des 2026, 22.06 | 91m | 23.925 | 0 | — | — | 0 |
| Anindya | IDN Live | hlo | 26 Des 2026, 21.54 | 94m | 10.020 | 0 | — | — | 0 |
| Greesel | IDN Live | helow | 26 Des 2026, 21.52 | 91m | 12.787 | 0 | — | — | 0 |
| Olla | SHOWROOM |  | 26 Des 2026, 21.43 | 121m | 5.497 | 1.436 | 13.342 | 1.196 | 2.402 |
| Maxine | IDN Live | terimakaci KKG 🥺💓 | 26 Des 2026, 21.21 | 94m | 8.609 | 0 | — | — | 0 |
| Levi | IDN Live | hai | 26 Des 2026, 21.04 | 94m | 10.732 | 0 | — | — | 0 |
| Sona | IDN Live | haii | 26 Des 2026, 21.00 | 111m | 9.717 | 0 | — | — | 0 |
| Jessi | IDN Live | abis vc | 26 Des 2026, 20.51 | 101m | 9.542 | 0 | — | — | 0 |
| Fahira | IDN Live | Princess imup | 26 Des 2026, 20.35 | 117m | 10.460 | 0 | — | — | 0 |
| Kathrina | IDN Live | temenin pergi | 26 Des 2026, 20.29 | 63m | 8.877 | 0 | — | — | 0 |
| Intan | IDN Live | temenin mam taichan | 26 Des 2026, 19.51 | 103m | 11.872 | 0 | — | — | 0 |
| JKT48 | IDN Live | Pertaruhan Cinta - 2026/12/26 | 26 Des 2026, 18.43 | 160m | 2.095 | 0 | — | — | 0 |
| Maira | IDN Live | Ayo ngobrol bareng! | 26 Des 2026, 18.28 | 55m | 4.041 | 0 | — | — | 0 |
| Gita | IDN Live | Gits | 26 Des 2026, 18.25 | 61m | 8.377 | 0 | — | — | 0 |
| Virgi | IDN Live | iya | 26 Des 2026, 18.21 | 60m | 8.163 | 0 | — | — | 0 |
| Ekin | IDN Live | hai hai | 26 Des 2026, 18.20 | 62m | 10.997 | 0 | — | — | 0 |
| Maira | IDN Live | Kangen maira?, join aja | 26 Des 2026, 18.20 | 4m | 575 | 0 | — | — | 0 |
| Rilly | IDN Live | YAUR | 26 Des 2026, 18.20 | 61m | 4.928 | 0 | — | — | 0 |
| Jemima | IDN Live | Ayo ngobrol bareng! | 26 Des 2026, 18.20 | 61m | 10.092 | 0 | — | — | 0 |
| Mikaela | IDN Live | Ayo ngobrol bareng! | 26 Des 2026, 18.19 | 64m | 8.911 | 0 | — | — | 0 |
| Giaa | IDN Live | p | 26 Des 2026, 18.19 | 62m | 5.332 | 0 | — | — | 0 |
| Elin | IDN Live | Yowww | 26 Des 2026, 15.32 | 39m | 1.702 | 0 | — | — | 0 |
| Lily | IDN Live | Grwm sebentarr | 26 Des 2026, 14.06 | 23m | 6.561 | 0 | — | — | 0 |
| Danella | IDN Live | Ayo ngobrol bareng! | 26 Des 2026, 13.57 | 7m | 550 | 0 | — | — | 0 |
| Daisy | IDN Live | hiii | 26 Des 2026, 13.53 | 10m | 1.222 | 0 | — | — | 0 |
| Michie | IDN Live | hai guys | 26 Des 2026, 13.53 | 11m | 4.285 | 0 | — | — | 0 |
| JKT48 | IDN Live | KIRA KIRA GIRLS - 2026/12/26 | 26 Des 2026, 13.42 | 149m | 566 | 0 | — | — | 0 |
| Oniel | IDN Live | 🙌🏻 | 26 Des 2026, 13.10 | 90m | 11.211 | 0 | — | — | 0 |
| Eli | IDN Live | Annyeong | 26 Des 2026, 11.23 | 147m | 7.521 | 0 | — | — | 0 |

## Lisensi

Kode proyek ini menggunakan [MIT License](LICENSE). Lisensi ini tidak memberikan hak atas konten pihak ketiga, termasuk foto, video, merek, dan konten dari platform sumber.

---
Sumber: endpoint publik `api.idn.app/graphql` dan `showroom-live.com/api`. Proyek fans, tidak berafiliasi dengan JKT48, IDN, atau SHOWROOM.
