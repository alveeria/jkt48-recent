# jkt48-recent

[AUTO] Riwayat live member JKT48 di **IDN Live** dan **SHOWROOM**, dipantau oleh program di GitHub Actions dengan jeda 30 detik setelah tiap siklus polling.
Data publik, bebas dipakai. Terakhir diperbarui: 26 Des 2026, 22.25 WIB.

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
| Fahira | IDN Live | Princess imup | 26 Des 2026, 20.35 | 10.051 |
| Jessi | IDN Live | abis vc | 26 Des 2026, 20.51 | 8.997 |
| Sona | IDN Live | haii | 26 Des 2026, 21.00 | 6.505 |
| Levi | IDN Live | hai | 26 Des 2026, 21.04 | 9.514 |
| Maxine | IDN Live | terimakaci KKG 🥺💓 | 26 Des 2026, 21.21 | 5.322 |
| Olla | SHOWROOM |  | 26 Des 2026, 21.43 | 3.422 |
| Greesel | IDN Live | helow | 26 Des 2026, 21.52 | 5.103 |
| Anindya | IDN Live | hlo | 26 Des 2026, 21.54 | 4.261 |
| Erine | IDN Live | hai | 26 Des 2026, 22.06 | 7.656 |
| Nayla | IDN Live | Habis main  | 26 Des 2026, 22.06 | 3.822 |
| Cynthia | IDN Live | Ayo ngobrol bareng! | 26 Des 2026, 22.07 | 3.250 |
| Trisha | IDN Live | haiii | 26 Des 2026, 22.07 | 5.342 |
| Daisy | IDN Live | hiii | 26 Des 2026, 22.13 | 1.390 |

## Live terakhir — Des 2026

| Member | Platform | Caption | Mulai (WIB) | Durasi | Penonton puncak | Gift | Gold / Poin | Star | Komentar |
|---|---|---|---|---|---|---|---|---|---|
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
| Indah | IDN Live | Ayo ngobrol bareng! | 26 Des 2026, 10.48 | 91m | 8.865 | 0 | — | — | 0 |
| Mikaela | IDN Live | Ayo ngobrol bareng! | 25 Des 2026, 23.47 | 63m | 4.112 | 0 | — | — | 0 |
| Delynn | IDN Live | Xmas | 25 Des 2026, 23.24 | 101m | 19.348 | 0 | — | — | 0 |
| Trisha | IDN Live | haai | 25 Des 2026, 23.20 | 105m | 18.969 | 0 | — | — | 0 |
| Lia | SHOWROOM |  | 25 Des 2026, 22.59 | 21m | 2.514 | 652 | 7.530 | 597 | 294 |
| Ekin | IDN Live | hai hai | 25 Des 2026, 22.58 | 22m | 3.587 | 0 | — | — | 0 |
| Giaa | IDN Live | p | 25 Des 2026, 22.16 | 64m | 3.073 | 0 | — | — | 0 |
| Intan | IDN Live | freekitiew | 25 Des 2026, 20.59 | 99m | 12.313 | 0 | — | — | 0 |
| Bella | IDN Live | Hellooo | 25 Des 2026, 20.52 | 92m | 7.617 | 0 | — | — | 0 |
| Gracie | IDN Live | Ayo ngobrol bareng! | 25 Des 2026, 20.39 | 108m | 12.847 | 0 | — | — | 0 |
| Kathrina | IDN Live | temenin pergi | 25 Des 2026, 20.11 | 64m | 10.147 | 0 | — | — | 0 |
| Ralyne | IDN Live | HAIII | 25 Des 2026, 19.58 | 40m | 3.830 | 0 | — | — | 0 |
| Lulu | IDN Live | mlm | 25 Des 2026, 19.45 | 91m | 9.181 | 0 | — | — | 0 |
| Maira | IDN Live | Kangen maira?, join aja | 25 Des 2026, 19.42 | 69m | 5.868 | 0 | — | — | 0 |
| Fera | IDN Live | Ayo masuk | 25 Des 2026, 19.30 | 79m | 5.681 | 0 | — | — | 0 |
| Eli | IDN Live | Annyeong | 25 Des 2026, 18.03 | 113m | 8.888 | 0 | — | — | 0 |
| Michie | IDN Live | hai guys | 25 Des 2026, 17.40 | 38m | 10.413 | 0 | — | — | 0 |
| Cynthia | IDN Live | Ayo ngobrol bareng! | 25 Des 2026, 17.35 | 86m | 11.341 | 0 | — | — | 0 |
| Sona | IDN Live | haii | 25 Des 2026, 17.31 | 57m | 5.338 | 0 | — | — | 0 |
| Fahira | IDN Live | Princess imup | 25 Des 2026, 17.04 | 109m | 10.532 | 0 | — | — | 0 |

## Lisensi

Kode proyek ini menggunakan [MIT License](LICENSE). Lisensi ini tidak memberikan hak atas konten pihak ketiga, termasuk foto, video, merek, dan konten dari platform sumber.

---
Sumber: endpoint publik `api.idn.app/graphql` dan `showroom-live.com/api`. Proyek fans, tidak berafiliasi dengan JKT48, IDN, atau SHOWROOM.
