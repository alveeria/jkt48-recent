# jkt48-recent

[AUTO] Riwayat live member JKT48 di **IDN Live** dan **SHOWROOM**, dipantau oleh program di GitHub Actions dengan jeda 30 detik setelah tiap siklus polling.
Data publik, bebas dipakai. Terakhir diperbarui: 22 Des 2026, 23.29 WIB.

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
| Jazzy | IDN Live | ini jeji | 22 Des 2026, 21.58 | 7.894 |
| Rilly | IDN Live | YAAAAASSSS  | 22 Des 2026, 22.02 | 6.900 |
| Jemima | IDN Live | Ayo ngobrol bareng! | 22 Des 2026, 22.05 | 9.790 |
| Lana | IDN Live | Haii | 22 Des 2026, 22.25 | 9.962 |
| Virgi | IDN Live | iya | 22 Des 2026, 22.46 | 6.005 |
| Maira | IDN Live | Kangen maira?, join aja | 22 Des 2026, 22.47 | 4.856 |
| Giaa | IDN Live | p | 22 Des 2026, 22.52 | 2.831 |
| Fritzy | IDN Live | Hii | 22 Des 2026, 22.58 | 7.298 |
| Trisha | IDN Live | haai | 22 Des 2026, 22.59 | 7.125 |
| Mikaela | IDN Live | Ayo ngobrol bareng! | 22 Des 2026, 23.03 | 2.184 |
| Nachia | IDN Live | Ayo ngobrol bareng! | 22 Des 2026, 23.18 | 2.389 |
| Delynn | IDN Live | Malms | 22 Des 2026, 23.27 | 249 |

## Live terakhir — Des 2026

| Member | Platform | Caption | Mulai (WIB) | Durasi | Penonton puncak | Gift | Gold / Poin | Star | Komentar |
|---|---|---|---|---|---|---|---|---|---|
| Mikaela | IDN Live | Ayo ngobrol bareng! | 22 Des 2026, 22.50 | 13m | 1.748 | 0 | — | — | 0 |
| Danella | IDN Live | Ayo ngobrol bareng! | 22 Des 2026, 21.12 | 64m | 2.717 | 0 | — | — | 0 |
| Michie | IDN Live | hai guys | 22 Des 2026, 21.07 | 84m | 19.771 | 0 | — | — | 0 |
| Levi | IDN Live | hai | 22 Des 2026, 21.05 | 100m | 11.672 | 0 | — | — | 0 |
| Rara | IDN Live | Hai hai hai | 22 Des 2026, 21.01 | 69m | 3.727 | 0 | — | — | 0 |
| Raisha | IDN Live | Ayo ngobrol bareng! | 22 Des 2026, 20.43 | 96m | 7.315 | 0 | — | — | 0 |
| Danella | IDN Live | Ayo ngobrol bareng! | 22 Des 2026, 20.38 | 33m | 2.195 | 0 | — | — | 0 |
| Anindya | IDN Live | hlo | 22 Des 2026, 20.37 | 92m | 10.586 | 0 | — | — | 0 |
| Fahira | IDN Live | Princess imup | 22 Des 2026, 20.30 | 106m | 9.396 | 0 | — | — | 0 |
| Fera | IDN Live | Ayo masuk | 22 Des 2026, 20.02 | 66m | 5.740 | 0 | — | — | 0 |
| Ralyne | IDN Live | HAIII | 22 Des 2026, 19.55 | 95m | 7.941 | 0 | — | — | 0 |
| Sona | IDN Live | haii | 22 Des 2026, 19.00 | 106m | 8.086 | 0 | — | — | 0 |
| Bella | IDN Live | Hellooo | 22 Des 2026, 17.30 | 109m | 8.896 | 0 | — | — | 0 |
| Lyn | IDN Live | hi | 22 Des 2026, 17.28 | 60m | 3.204 | 0 | — | — | 0 |
| Eli | IDN Live | Annyeong | 22 Des 2026, 16.52 | 141m | 8.155 | 0 | — | — | 0 |
| Elin | IDN Live | Hai | 22 Des 2026, 14.23 | 112m | 3.967 | 0 | — | — | 0 |
| Oniel | IDN Live | grem | 22 Des 2026, 13.18 | 70m | 5.464 | 0 | — | — | 0 |
| Greesel | IDN Live | helow | 22 Des 2026, 10.22 | 88m | 6.064 | 0 | — | — | 0 |
| Indah | IDN Live | Ayo ngobrol bareng! | 22 Des 2026, 08.30 | 89m | 4.902 | 0 | — | — | 0 |
| Virgi | IDN Live | iya | 21 Des 2026, 23.31 | 32m | 2.563 | 0 | — | — | 0 |
| Danella | IDN Live | Ayo ngobrol bareng! | 21 Des 2026, 23.24 | 61m | 2.663 | 0 | — | — | 0 |
| Daisy | IDN Live | Hellowww | 21 Des 2026, 23.21 | 35m | 1.753 | 0 | — | — | 0 |
| Maira | IDN Live | Ayo ngobrol bareng! | 21 Des 2026, 23.12 | 56m | 3.718 | 0 | — | — | 0 |
| Mikaela | IDN Live | Ayo ngobrol bareng! | 21 Des 2026, 22.28 | 91m | 7.045 | 0 | — | — | 0 |
| Ribka | IDN Live | Ayo ngobrol bareng! | 21 Des 2026, 22.23 | 85m | 9.068 | 0 | — | — | 0 |
| Maxine | IDN Live | haaaaiii | 21 Des 2026, 21.04 | 107m | 9.275 | 0 | — | — | 0 |
| Giaa | IDN Live | p | 21 Des 2026, 20.27 | 93m | 10.040 | 0 | — | — | 0 |
| Indah | IDN Live | Ayo ngobrol bareng! | 21 Des 2026, 16.27 | 89m | 11.727 | 0 | — | — | 0 |
| Gracie | IDN Live | hiii | 21 Des 2026, 16.23 | 102m | 15.802 | 0 | — | — | 0 |
| Gracie | IDN Live | hiii | 21 Des 2026, 16.20 | 2m | 375 | 0 | — | — | 0 |
| Raisha | IDN Live | Ayo ngobrol bareng! | 21 Des 2026, 15.57 | 34m | 3.578 | 0 | — | — | 0 |
| Olla | IDN Live | Ayo ngobrol bareng! | 21 Des 2026, 14.39 | 60m | 5.817 | 0 | — | — | 0 |
| Marsha | IDN Live | Ayo ngobrol bareng! | 21 Des 2026, 14.02 | 95m | 16.940 | 0 | — | — | 0 |
| Eli | IDN Live | Annyeong | 21 Des 2026, 14.02 | 98m | 12.192 | 0 | — | — | 0 |
| Olla | IDN Live | Ayo ngobrol bareng! | 21 Des 2026, 14.01 | 37m | 9.818 | 0 | — | — | 0 |
| Greesel | IDN Live | helow | 21 Des 2026, 14.01 | 59m | 12.344 | 0 | — | — | 0 |
| Lia | IDN Live | Ayo ngobrol bareng! | 21 Des 2026, 00.15 | 61m | 3.608 | 0 | — | — | 0 |
| Nayla | IDN Live | Hai | 21 Des 2026, 00.04 | 64m | 4.647 | 0 | — | — | 0 |
| Raisha | IDN Live | Ayo ngobrol bareng! | 21 Des 2026, 00.03 | 68m | 5.209 | 0 | — | — | 0 |
| Cynthia | IDN Live | Ayo ngobrol bareng! | 21 Des 2026, 00.01 | 63m | 5.392 | 0 | — | — | 0 |

## Lisensi

Kode proyek ini menggunakan [MIT License](LICENSE). Lisensi ini tidak memberikan hak atas konten pihak ketiga, termasuk foto, video, merek, dan konten dari platform sumber.

---
Sumber: endpoint publik `api.idn.app/graphql` dan `showroom-live.com/api`. Proyek fans, tidak berafiliasi dengan JKT48, IDN, atau SHOWROOM.
