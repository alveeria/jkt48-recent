# jkt48-recent

[AUTO] Riwayat live member JKT48 di **IDN Live** dan **SHOWROOM**, dipantau oleh program di GitHub Actions dengan jeda 30 detik setelah tiap siklus polling.
Data publik, bebas dipakai. Terakhir diperbarui: 31 Des 2026, 22.33 WIB.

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
| Anindya | IDN Live | hlo | 31 Des 2026, 20.43 | 15.610 |
| Fiony | SHOWROOM | 2026 👉🏻 2027 | 31 Des 2026, 21.21 | 9.251 |
| Fahira | IDN Live | haiii💗 | 31 Des 2026, 21.30 | 9.925 |
| Jemima | IDN Live | Ayo ngobrol bareng! | 31 Des 2026, 21.52 | 6.945 |
| Trisha | IDN Live | haaai | 31 Des 2026, 22.12 | 6.822 |
| Michie | IDN Live | hai guys | 31 Des 2026, 22.17 | 5.175 |
| Fritzy | IDN Live | hi spesial hehe | 31 Des 2026, 22.32 | 118 |

## Live terakhir — Des 2026

| Member | Platform | Caption | Mulai (WIB) | Durasi | Penonton puncak | Gift | Gold / Poin | Star | Komentar |
|---|---|---|---|---|---|---|---|---|---|
| Michie | IDN Live | hai guys | 31 Des 2026, 21.32 | 42m | 14.667 | 0 | — | — | 0 |
| Levi | IDN Live | hai | 31 Des 2026, 19.15 | 93m | 16.788 | 0 | — | — | 0 |
| Erine | IDN Live | hai | 31 Des 2026, 19.02 | 93m | 30.798 | 0 | — | — | 0 |
| Fera | IDN Live | Ayo masuk | 31 Des 2026, 18.59 | 61m | 10.922 | 0 | — | — | 0 |
| Sona | IDN Live | ak di paris | 31 Des 2026, 18.39 | 67m | 10.871 | 0 | — | — | 0 |
| Sona | IDN Live | ak di paris | 31 Des 2026, 18.33 | 5m | 732 | 0 | — | — | 0 |
| Sona | IDN Live | ak di paris | 31 Des 2026, 18.30 | 1m | 75 | 0 | — | — | 0 |
| Lily | IDN Live | Hii   | 31 Des 2026, 16.18 | 48m | 9.669 | 0 | — | — | 0 |
| Eli | IDN Live | Annyeong | 31 Des 2026, 15.59 | 16m | 1.911 | 0 | — | — | 0 |
| Maxine | IDN Live | 💓 | 31 Des 2026, 15.35 | 41m | 4.038 | 0 | — | — | 0 |
| Rara | IDN Live | Lagi liburan ya? | 31 Des 2026, 15.30 | 78m | 6.431 | 0 | — | — | 0 |
| Bella | IDN Live | Hellooo | 31 Des 2026, 15.29 | 46m | 4.714 | 0 | — | — | 0 |
| Indah | IDN Live | Ayo ngobrol bareng! | 31 Des 2026, 12.52 | 92m | 8.072 | 0 | — | — | 0 |
| Christy | IDN Live | Wedeh | 31 Des 2026, 11.37 | 33m | 13.052 | 0 | — | — | 0 |
| Kathrina | IDN Live | jajan | 31 Des 2026, 11.31 | 34m | 12.821 | 0 | — | — | 0 |
| Marsha | IDN Live | Ayo ngobrol bareng! | 31 Des 2026, 11.31 | 32m | 11.611 | 0 | — | — | 0 |
| Trisha | IDN Live | haai | 30 Des 2026, 23.46 | 91m | 13.217 | 0 | — | — | 0 |
| Erine | IDN Live | hai | 30 Des 2026, 23.31 | 93m | 19.376 | 0 | — | — | 0 |
| Oniel | IDN Live | 🙌🏻 | 30 Des 2026, 23.21 | 36m | 5.564 | 0 | — | — | 0 |
| Nayla | SHOWROOM |  | 30 Des 2026, 23.08 | 100m | 3.996 | 1.007 | 13.778 | 497 | 1.018 |
| Anindya | IDN Live | hlo | 30 Des 2026, 23.00 | 97m | 11.550 | 0 | — | — | 0 |
| Michie | IDN Live | hai guys | 30 Des 2026, 22.41 | 104m | 23.199 | 0 | — | — | 0 |
| Jessi | IDN Live | hi | 30 Des 2026, 22.17 | 107m | 12.134 | 0 | — | — | 0 |
| Lana | IDN Live | Haii | 30 Des 2026, 22.03 | 97m | 14.363 | 0 | — | — | 0 |
| Jemima | IDN Live | Ayo ngobrol bareng! | 30 Des 2026, 21.56 | 105m | 11.684 | 0 | — | — | 0 |
| Jazzy | IDN Live | ini jeji | 30 Des 2026, 21.50 | 63m | 4.976 | 0 | — | — | 0 |
| Ekin | IDN Live | hai hai | 30 Des 2026, 21.39 | 119m | 19.155 | 0 | — | — | 0 |
| Maxine | IDN Live | dor | 30 Des 2026, 21.35 | 71m | 6.752 | 0 | — | — | 0 |
| Gracie | IDN Live | Ayo ngobrol bareng! | 30 Des 2026, 21.32 | 96m | 13.847 | 0 | — | — | 0 |
| Sona | IDN Live | haii | 30 Des 2026, 21.00 | 96m | 9.189 | 0 | — | — | 0 |
| Fera | IDN Live | Ayo masuk | 30 Des 2026, 20.59 | 85m | 7.378 | 0 | — | — | 0 |
| Carissa | IDN Live | Tebak apa yang berbeda 😽 | 30 Des 2026, 20.30 | 103m | 9.540 | 0 | — | — | 0 |
| Raisha | IDN Live | Ayo ngobrol bareng! | 30 Des 2026, 20.26 | 74m | 7.867 | 0 | — | — | 0 |
| Greesel | IDN Live | helow | 30 Des 2026, 20.09 | 98m | 12.955 | 0 | — | — | 0 |
| Fahira | IDN Live | Princess imup | 30 Des 2026, 17.05 | 96m | 6.529 | 0 | — | — | 0 |
| Bella | IDN Live | Hellooo | 30 Des 2026, 15.09 | 92m | 7.604 | 0 | — | — | 0 |
| Intan | IDN Live | tmnin grwm mau maen | 30 Des 2026, 14.43 | 83m | 12.845 | 0 | — | — | 0 |
| Christy | IDN Live | Wedeh | 30 Des 2026, 14.15 | 64m | 25.081 | 0 | — | — | 0 |
| Kathrina | IDN Live | jajan | 30 Des 2026, 14.12 | 60m | 22.307 | 0 | — | — | 0 |
| Marsha | IDN Live | Ayo ngobrol bareng! | 30 Des 2026, 13.48 | 91m | 23.454 | 0 | — | — | 0 |

## Lisensi

Kode proyek ini menggunakan [MIT License](LICENSE). Lisensi ini tidak memberikan hak atas konten pihak ketiga, termasuk foto, video, merek, dan konten dari platform sumber.

---
Sumber: endpoint publik `api.idn.app/graphql` dan `showroom-live.com/api`. Proyek fans, tidak berafiliasi dengan JKT48, IDN, atau SHOWROOM.
