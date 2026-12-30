# jkt48-recent

[AUTO] Riwayat live member JKT48 di **IDN Live** dan **SHOWROOM**, dipantau oleh program di GitHub Actions dengan jeda 30 detik setelah tiap siklus polling.
Data publik, bebas dipakai. Terakhir diperbarui: 30 Des 2026, 22.12 WIB.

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
| Fera | IDN Live | Ayo masuk | 30 Des 2026, 20.59 | 6.318 |
| Sona | IDN Live | haii | 30 Des 2026, 21.00 | 7.345 |
| Carissa | IDN Live | Tebak apa yang berbeda 😽 | 30 Des 2026, 20.30 | 9.540 |
| Gracie | IDN Live | Ayo ngobrol bareng! | 30 Des 2026, 21.32 | 6.487 |
| Maxine | IDN Live | dor | 30 Des 2026, 21.35 | 3.787 |
| Ekin | IDN Live | hai hai | 30 Des 2026, 21.39 | 7.195 |
| Jazzy | IDN Live | ini jeji | 30 Des 2026, 21.50 | 1.760 |
| Jemima | IDN Live | Ayo ngobrol bareng! | 30 Des 2026, 21.56 | 2.150 |
| Lana | IDN Live | Haii | 30 Des 2026, 22.03 | 1.842 |

## Live terakhir — Des 2026

| Member | Platform | Caption | Mulai (WIB) | Durasi | Penonton puncak | Gift | Gold / Poin | Star | Komentar |
|---|---|---|---|---|---|---|---|---|---|
| Raisha | IDN Live | Ayo ngobrol bareng! | 30 Des 2026, 20.26 | 74m | 7.867 | 0 | — | — | 0 |
| Greesel | IDN Live | helow | 30 Des 2026, 20.09 | 98m | 12.955 | 0 | — | — | 0 |
| Fahira | IDN Live | Princess imup | 30 Des 2026, 17.05 | 96m | 6.529 | 0 | — | — | 0 |
| Bella | IDN Live | Hellooo | 30 Des 2026, 15.09 | 92m | 7.604 | 0 | — | — | 0 |
| Intan | IDN Live | tmnin grwm mau maen | 30 Des 2026, 14.43 | 83m | 12.845 | 0 | — | — | 0 |
| Christy | IDN Live | Wedeh | 30 Des 2026, 14.15 | 64m | 25.081 | 0 | — | — | 0 |
| Kathrina | IDN Live | jajan | 30 Des 2026, 14.12 | 60m | 22.307 | 0 | — | — | 0 |
| Marsha | IDN Live | Ayo ngobrol bareng! | 30 Des 2026, 13.48 | 91m | 23.454 | 0 | — | — | 0 |
| Oniel | IDN Live | 🙌🏻 | 30 Des 2026, 12.32 | 62m | 5.899 | 0 | — | — | 0 |
| Indah | IDN Live | Ayo ngobrol bareng! | 30 Des 2026, 08.59 | 91m | 6.875 | 0 | — | — | 0 |
| Erine | IDN Live | hai | 30 Des 2026, 00.29 | 99m | 14.530 | 0 | — | — | 0 |
| Aralie | IDN Live | absen dulu  | 29 Des 2026, 23.29 | 100m | 21.471 | 0 | — | — | 0 |
| Trisha | IDN Live | haai | 29 Des 2026, 23.20 | 104m | 20.792 | 0 | — | — | 0 |
| Anindya | IDN Live | hlo | 29 Des 2026, 23.00 | 98m | 11.638 | 0 | — | — | 0 |
| Levi | IDN Live | hai | 29 Des 2026, 22.54 | 94m | 12.809 | 0 | — | — | 0 |
| Ralyne | IDN Live | HAIII | 29 Des 2026, 19.54 | 56m | 4.515 | 0 | — | — | 0 |
| Fahira | IDN Live | Princess imup | 29 Des 2026, 19.33 | 77m | 6.932 | 0 | — | — | 0 |
| Rara | IDN Live | Halllooo | 29 Des 2026, 19.15 | 76m | 5.008 | 0 | — | — | 0 |
| Eli | IDN Live | Annyeong | 29 Des 2026, 19.02 | 103m | 8.209 | 0 | — | — | 0 |
| Oniel | IDN Live | 🙌🏻 | 29 Des 2026, 16.59 | 60m | 9.548 | 0 | — | — | 0 |
| Oniel | IDN Live | 🙌🏻 | 29 Des 2026, 16.56 | 0m | 0 | 0 | — | — | 0 |
| Jazzy | IDN Live | ini jeji | 29 Des 2026, 16.48 | 92m | 10.922 | 0 | — | — | 0 |
| Nayla | SHOWROOM |  | 29 Des 2026, 16.38 | 39m | 2.846 | 563 | 4.990 | 274 | 726 |
| Kathrina | IDN Live | temenin pergi | 29 Des 2026, 16.05 | 66m | 22.404 | 0 | — | — | 0 |
| Christy | IDN Live | Wedeh | 29 Des 2026, 16.04 | 65m | 40.579 | 0 | — | — | 0 |
| Marsha | IDN Live | Haiiiuuu | 29 Des 2026, 16.03 | 64m | 39.449 | 0 | — | — | 0 |
| Maxine | IDN Live | hai | 29 Des 2026, 15.35 | 115m | 26.414 | 0 | — | — | 0 |
| Lulu | IDN Live | hi | 29 Des 2026, 13.34 | 6m | 717 | 0 | — | — | 0 |
| Bella | IDN Live | Hellooo | 29 Des 2026, 12.44 | 56m | 5.619 | 0 | — | — | 0 |
| Marsha | IDN Live | Ayo ngobrol bareng! | 29 Des 2026, 11.02 | 42m | 23.473 | 0 | — | — | 0 |
| Marsha | IDN Live | Ayo ngobrol bareng! | 29 Des 2026, 10.57 | 3m | 2.647 | 0 | — | — | 0 |
| Christy | IDN Live | Wedeh | 29 Des 2026, 10.56 | 44m | 29.438 | 0 | — | — | 0 |
| Kathrina | IDN Live | temenin pergi | 29 Des 2026, 10.56 | 43m | 27.617 | 0 | — | — | 0 |
| Marsha | IDN Live | Ayo ngobrol bareng! | 29 Des 2026, 10.52 | 3m | 2.217 | 0 | — | — | 0 |
| Oniel | IDN Live | 🙌🏻 | 29 Des 2026, 00.11 | 32m | 4.045 | 0 | — | — | 0 |
| Trisha | IDN Live | haai | 28 Des 2026, 23.29 | 98m | 13.775 | 0 | — | — | 0 |
| Mikaela | IDN Live | Ayo ngobrol bareng! | 28 Des 2026, 23.05 | 55m | 6.151 | 0 | — | — | 0 |
| Lulu | IDN Live | hi | 28 Des 2026, 22.19 | 92m | 9.611 | 0 | — | — | 0 |
| JKT48 | IDN Live | Pertaruhan Cinta - 2026/12/28 | 28 Des 2026, 18.44 | 120m | 2.281 | 0 | — | — | 0 |
| Gita | IDN Live | Gits | 28 Des 2026, 17.58 | 62m | 10.682 | 0 | — | — | 0 |

## Lisensi

Kode proyek ini menggunakan [MIT License](LICENSE). Lisensi ini tidak memberikan hak atas konten pihak ketiga, termasuk foto, video, merek, dan konten dari platform sumber.

---
Sumber: endpoint publik `api.idn.app/graphql` dan `showroom-live.com/api`. Proyek fans, tidak berafiliasi dengan JKT48, IDN, atau SHOWROOM.
