# jkt48-recent

[AUTO] Riwayat live member JKT48 di **IDN Live** dan **SHOWROOM**, dipantau oleh program di GitHub Actions dengan jeda 30 detik setelah tiap siklus polling.
Data publik, bebas dipakai. Terakhir diperbarui: 24 Des 2026, 00.10 WIB.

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
| Aralie | IDN Live | absen dulu  | 23 Des 2026, 23.01 | 15.649 |
| Erine | IDN Live | hai | 23 Des 2026, 23.01 | 17.668 |
| Anindya | IDN Live | hlo | 23 Des 2026, 23.14 | 5.144 |
| Nayla | IDN Live | Habis main  | 23 Des 2026, 23.21 | 3.961 |
| Lily | IDN Live | Hai | 24 Des 2026, 00.04 | 1.736 |

## Live terakhir — Des 2026

| Member | Platform | Caption | Mulai (WIB) | Durasi | Penonton puncak | Gift | Gold / Poin | Star | Komentar |
|---|---|---|---|---|---|---|---|---|---|
| Cynthia | IDN Live | Ayo ngobrol bareng! | 23 Des 2026, 21.40 | 88m | 8.745 | 0 | — | — | 0 |
| Ribka | IDN Live | Ayo ngobrol bareng! | 23 Des 2026, 21.30 | 98m | 12.155 | 0 | — | — | 0 |
| Michie | IDN Live | hai guys | 23 Des 2026, 19.37 | 10m | 3.803 | 0 | — | — | 0 |
| Greesel | IDN Live | helow | 23 Des 2026, 19.36 | 10m | 2.919 | 0 | — | — | 0 |
| JKT48 | IDN Live | KIRA KIRA GIRLS - 2026/12/23 | 23 Des 2026, 18.44 | 63m | 309 | 0 | — | — | 0 |
| Muthe | IDN Live | Hi | 23 Des 2026, 17.29 | 91m | 12.733 | 0 | — | — | 0 |
| Jessi | IDN Live | Ayo ngobrol bareng! | 23 Des 2026, 17.28 | 91m | 10.361 | 0 | — | — | 0 |
| Elin | IDN Live | Hai | 23 Des 2026, 16.15 | 92m | 4.707 | 0 | — | — | 0 |
| Fera | IDN Live | Ayo masuk | 23 Des 2026, 16.10 | 62m | 4.336 | 0 | — | — | 0 |
| Fera | IDN Live | Ayo masuk | 23 Des 2026, 15.59 | 10m | 1.559 | 0 | — | — | 0 |
| JKT48 | IDN Live | TEMEN MAIN EP.4!!! | 23 Des 2026, 15.52 | 77m | 13.300 | 0 | — | — | 0 |
| Lyn | IDN Live | hi | 23 Des 2026, 15.45 | 61m | 6.676 | 0 | — | — | 0 |
| Eli | IDN Live | Annyeong | 23 Des 2026, 14.35 | 109m | 6.986 | 0 | — | — | 0 |
| Jazzy | IDN Live | ini jeji | 23 Des 2026, 12.59 | 32m | 2.905 | 0 | — | — | 0 |
| Oniel | IDN Live | grem | 23 Des 2026, 12.30 | 61m | 6.056 | 0 | — | — | 0 |
| Oniel | IDN Live | grem | 23 Des 2026, 12.29 | 0m | 0 | 0 | — | — | 0 |
| Danella | IDN Live | Ayo ngobrol bareng! | 23 Des 2026, 11.25 | 63m | 1.895 | 0 | — | — | 0 |
| Danella | IDN Live | Ayo ngobrol bareng! | 23 Des 2026, 10.52 | 32m | 2.006 | 0 | — | — | 0 |
| Erine | IDN Live | hai | 23 Des 2026, 01.07 | 70m | 7.455 | 0 | — | — | 0 |
| Nayla | IDN Live | Hai | 23 Des 2026, 01.06 | 70m | 4.453 | 0 | — | — | 0 |
| Virgi | IDN Live | iya | 22 Des 2026, 23.47 | 4m | 397 | 0 | — | — | 0 |
| Delynn | IDN Live | Malms | 22 Des 2026, 23.27 | 36m | 10.085 | 0 | — | — | 0 |
| Nachia | IDN Live | Ayo ngobrol bareng! | 22 Des 2026, 23.18 | 45m | 8.561 | 0 | — | — | 0 |
| Mikaela | IDN Live | Ayo ngobrol bareng! | 22 Des 2026, 23.03 | 60m | 5.085 | 0 | — | — | 0 |
| Trisha | IDN Live | haai | 22 Des 2026, 22.59 | 64m | 13.969 | 0 | — | — | 0 |
| Fritzy | IDN Live | Hii | 22 Des 2026, 22.58 | 30m | 7.298 | 0 | — | — | 0 |
| Giaa | IDN Live | p | 22 Des 2026, 22.52 | 71m | 5.811 | 0 | — | — | 0 |
| Mikaela | IDN Live | Ayo ngobrol bareng! | 22 Des 2026, 22.50 | 13m | 1.748 | 0 | — | — | 0 |
| Maira | IDN Live | Kangen maira?, join aja | 22 Des 2026, 22.47 | 65m | 7.296 | 0 | — | — | 0 |
| Virgi | IDN Live | iya | 22 Des 2026, 22.46 | 58m | 6.730 | 0 | — | — | 0 |
| Lana | IDN Live | Haii | 22 Des 2026, 22.25 | 97m | 13.124 | 0 | — | — | 0 |
| Jemima | IDN Live | Ayo ngobrol bareng! | 22 Des 2026, 22.05 | 100m | 11.172 | 0 | — | — | 0 |
| Rilly | IDN Live | YAAAAASSSS  | 22 Des 2026, 22.02 | 104m | 8.076 | 0 | — | — | 0 |
| Jazzy | IDN Live | ini jeji | 22 Des 2026, 21.58 | 102m | 8.582 | 0 | — | — | 0 |
| Danella | IDN Live | Ayo ngobrol bareng! | 22 Des 2026, 21.12 | 64m | 2.717 | 0 | — | — | 0 |
| Michie | IDN Live | hai guys | 22 Des 2026, 21.07 | 84m | 19.771 | 0 | — | — | 0 |
| Levi | IDN Live | hai | 22 Des 2026, 21.05 | 100m | 11.672 | 0 | — | — | 0 |
| Rara | IDN Live | Hai hai hai | 22 Des 2026, 21.01 | 69m | 3.727 | 0 | — | — | 0 |
| Raisha | IDN Live | Ayo ngobrol bareng! | 22 Des 2026, 20.43 | 96m | 7.315 | 0 | — | — | 0 |
| Danella | IDN Live | Ayo ngobrol bareng! | 22 Des 2026, 20.38 | 33m | 2.195 | 0 | — | — | 0 |

## Lisensi

Kode proyek ini menggunakan [MIT License](LICENSE). Lisensi ini tidak memberikan hak atas konten pihak ketiga, termasuk foto, video, merek, dan konten dari platform sumber.

---
Sumber: endpoint publik `api.idn.app/graphql` dan `showroom-live.com/api`. Proyek fans, tidak berafiliasi dengan JKT48, IDN, atau SHOWROOM.
