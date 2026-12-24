# jkt48-recent

[AUTO] Riwayat live member JKT48 di **IDN Live** dan **SHOWROOM**, dipantau oleh program di GitHub Actions dengan jeda 30 detik setelah tiap siklus polling.
Data publik, bebas dipakai. Terakhir diperbarui: 25 Des 2026, 00.45 WIB.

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
| Aralie | IDN Live | absen dulu  | 25 Des 2026, 00.23 | 5.648 |
| Mikaela | IDN Live | Ayo ngobrol bareng! | 24 Des 2026, 23.37 | 5.660 |
| Trisha | IDN Live | haaii | 24 Des 2026, 23.23 | 14.572 |
| Nayla | IDN Live | Habis main  | 24 Des 2026, 23.52 | 4.227 |
| Erine | IDN Live | hai | 25 Des 2026, 00.23 | 7.038 |
| Delynn | IDN Live | HELOHELO  | 24 Des 2026, 23.17 | 15.272 |
| Ribka | IDN Live | P | 24 Des 2026, 23.12 | 12.431 |

## Live terakhir — Des 2026

| Member | Platform | Caption | Mulai (WIB) | Durasi | Penonton puncak | Gift | Gold / Poin | Star | Komentar |
|---|---|---|---|---|---|---|---|---|---|
| Ekin | IDN Live | hai hai | 24 Des 2026, 22.31 | 15m | 2.907 | 0 | — | — | 0 |
| Anindya | IDN Live | hlo | 24 Des 2026, 22.30 | 17m | 1.508 | 0 | — | — | 0 |
| Giaa | IDN Live | p | 24 Des 2026, 22.26 | 21m | 1.092 | 0 | — | — | 0 |
| Intan | IDN Live | freekitiew | 24 Des 2026, 22.15 | 32m | 4.981 | 0 | — | — | 0 |
| Nachia | IDN Live | Ayo ngobrol bareng! | 24 Des 2026, 21.43 | 64m | 11.925 | 0 | — | — | 0 |
| Heidi | IDN Live | malem | 24 Des 2026, 21.40 | 65m | 3.632 | 0 | — | — | 0 |
| Rilly | IDN Live | YAAAAASSSS  | 24 Des 2026, 21.29 | 77m | 4.915 | 0 | — | — | 0 |
| Rilly | IDN Live | YAAAAASSSS  | 24 Des 2026, 21.28 | 1m | 48 | 0 | — | — | 0 |
| Jemima | IDN Live | Ayo ngobrol bareng! | 24 Des 2026, 21.25 | 81m | 9.877 | 0 | — | — | 0 |
| Rilly | IDN Live | YAAAAASSSS  | 24 Des 2026, 21.25 | 2m | 130 | 0 | — | — | 0 |
| Eli | IDN Live | Annyeong | 24 Des 2026, 21.05 | 102m | 8.159 | 0 | — | — | 0 |
| Lana | IDN Live | Haii | 24 Des 2026, 21.00 | 101m | 12.181 | 0 | — | — | 0 |
| Rara | IDN Live | Yooo | 24 Des 2026, 20.24 | 66m | 4.213 | 0 | — | — | 0 |
| Elin | IDN Live | Hai | 24 Des 2026, 20.16 | 93m | 5.012 | 0 | — | — | 0 |
| Gita | IDN Live | Gits | 24 Des 2026, 20.03 | 61m | 8.414 | 0 | — | — | 0 |
| Ralyne | IDN Live | HAIII | 24 Des 2026, 19.58 | 50m | 4.866 | 0 | — | — | 0 |
| Fritzy | IDN Live | eh live.. | 24 Des 2026, 19.42 | 76m | 10.609 | 0 | — | — | 0 |
| Maira | IDN Live | Ayo ngobrol bareng! | 24 Des 2026, 19.14 | 65m | 5.762 | 0 | — | — | 0 |
| Maira | IDN Live | Kangen maira?, join aja | 24 Des 2026, 19.13 | 0m | 46 | 0 | — | — | 0 |
| Maira | IDN Live | Kangen maira?, join aja | 24 Des 2026, 19.11 | 1m | 188 | 0 | — | — | 0 |
| Maira | IDN Live | Kangen maira?, join aja | 24 Des 2026, 19.09 | 1m | 47 | 0 | — | — | 0 |
| Fahira | IDN Live | Princess imup | 24 Des 2026, 19.01 | 121m | 10.460 | 0 | — | — | 0 |
| Carissa | IDN Live | Eyy kangen! Long time no see✌🏻😘 | 24 Des 2026, 17.29 | 100m | 6.364 | 0 | — | — | 0 |
| Maxine | IDN Live | hi | 24 Des 2026, 17.11 | 104m | 6.609 | 0 | — | — | 0 |
| Fera | IDN Live | Ayo masuk | 24 Des 2026, 16.59 | 82m | 5.114 | 0 | — | — | 0 |
| Sona | IDN Live | haii | 24 Des 2026, 16.30 | 98m | 6.344 | 0 | — | — | 0 |
| Oniel | IDN Live | 🙌🏻 | 24 Des 2026, 16.08 | 64m | 6.766 | 0 | — | — | 0 |
| Michie | IDN Live | hai guys | 24 Des 2026, 14.43 | 59m | 13.778 | 0 | — | — | 0 |
| Greesel | IDN Live | helow | 24 Des 2026, 14.37 | 65m | 12.149 | 0 | — | — | 0 |
| Virgi | IDN Live | iya | 24 Des 2026, 14.06 | 56m | 6.675 | 0 | — | — | 0 |
| Cynthia | IDN Live | Ayo ngobrol bareng! | 24 Des 2026, 12.12 | 61m | 4.413 | 0 | — | — | 0 |
| Levi | IDN Live | hai | 24 Des 2026, 08.39 | 93m | 6.401 | 0 | — | — | 0 |
| Lily | IDN Live | Hai | 24 Des 2026, 00.04 | 36m | 6.185 | 0 | — | — | 0 |
| Nayla | IDN Live | Habis main  | 23 Des 2026, 23.21 | 94m | 7.848 | 0 | — | — | 0 |
| Anindya | IDN Live | hlo | 23 Des 2026, 23.14 | 91m | 8.395 | 0 | — | — | 0 |
| Aralie | IDN Live | absen dulu  | 23 Des 2026, 23.01 | 97m | 21.031 | 0 | — | — | 0 |
| Erine | IDN Live | hai | 23 Des 2026, 23.01 | 97m | 24.010 | 0 | — | — | 0 |
| Cynthia | IDN Live | Ayo ngobrol bareng! | 23 Des 2026, 21.40 | 88m | 8.745 | 0 | — | — | 0 |
| Ribka | IDN Live | Ayo ngobrol bareng! | 23 Des 2026, 21.30 | 98m | 12.155 | 0 | — | — | 0 |
| Michie | IDN Live | hai guys | 23 Des 2026, 19.37 | 10m | 3.803 | 0 | — | — | 0 |

## Lisensi

Kode proyek ini menggunakan [MIT License](LICENSE). Lisensi ini tidak memberikan hak atas konten pihak ketiga, termasuk foto, video, merek, dan konten dari platform sumber.

---
Sumber: endpoint publik `api.idn.app/graphql` dan `showroom-live.com/api`. Proyek fans, tidak berafiliasi dengan JKT48, IDN, atau SHOWROOM.
