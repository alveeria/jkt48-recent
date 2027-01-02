# jkt48-recent

[AUTO] Riwayat live member JKT48 di **IDN Live** dan **SHOWROOM**, dipantau oleh program di GitHub Actions dengan jeda 30 detik setelah tiap siklus polling.
Data publik, bebas dipakai. Terakhir diperbarui: 2 Jan 2027, 22.17 WIB.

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
| `data/recent/YYYY-MM.json` | Arsip bulan UTC berjalan, contoh [`2027-01.json`](https://raw.githubusercontent.com/alveeria/jkt48-recent/main/data/recent/2027-01.json) |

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
| Levi | IDN Live | hai | 2 Jan 2027, 20.39 | 13.795 |
| Sona | IDN Live | ak di paris | 2 Jan 2027, 20.44 | 10.737 |
| Greesel | IDN Live | helow | 2 Jan 2027, 20.59 | 13.023 |
| Maxine | IDN Live | baru | 2 Jan 2027, 21.03 | 7.945 |
| Gracie | IDN Live | Ayo ngobrol bareng! | 2 Jan 2027, 21.32 | 7.057 |
| Anindya | IDN Live | yobro | 2 Jan 2027, 21.42 | 4.195 |

## Live terakhir — Jan 2027

| Member | Platform | Caption | Mulai (WIB) | Durasi | Penonton puncak | Gift | Gold / Poin | Star | Komentar |
|---|---|---|---|---|---|---|---|---|---|
| Indah | IDN Live | Ayo ngobrol bareng! | 2 Jan 2027, 20.49 | 63m | 11.375 | 0 | — | — | 0 |
| Oniel | IDN Live | 😁 | 2 Jan 2027, 20.38 | 6m | 2.044 | 0 | — | — | 0 |
| Oniel | IDN Live | 😁 | 2 Jan 2027, 20.01 | 32m | 9.696 | 0 | — | — | 0 |
| Oniel | IDN Live | 😁 | 2 Jan 2027, 20.01 | 37m | 10.697 | 0 | — | — | 0 |
| Jazzy | IDN Live | ini jeji | 2 Jan 2027, 20.00 | 91m | 13.590 | 0 | — | — | 0 |
| Lulu | IDN Live | hi | 2 Jan 2027, 19.47 | 90m | 12.002 | 0 | — | — | 0 |
| Maira | IDN Live | Kangen maira?, join aja | 2 Jan 2027, 19.02 | 65m | 6.096 | 0 | — | — | 0 |
| Fera | SHOWROOM |  | 2 Jan 2027, 18.59 | 66m | 3.272 | 933 | 13.108 | 312 | 1.235 |
| Ralyne | IDN Live | HAIII | 2 Jan 2027, 18.56 | 95m | 8.953 | 0 | — | — | 0 |
| Bella | IDN Live | Hay | 2 Jan 2027, 17.56 | 126m | 10.414 | 0 | — | — | 0 |
| Eli | IDN Live | Ngang ngong | 2 Jan 2027, 17.31 | 155m | 10.646 | 0 | — | — | 0 |
| Kathrina | IDN Live | jajan | 2 Jan 2027, 15.47 | 43m | 9.927 | 0 | — | — | 0 |
| Marsha | IDN Live | Ayo ngobrol bareng! | 2 Jan 2027, 15.47 | 43m | 11.307 | 0 | — | — | 0 |
| Anindya | IDN Live | hlo | 1 Jan 2027, 23.13 | 38m | 3.745 | 0 | — | — | 0 |
| Trisha | IDN Live | haai | 1 Jan 2027, 22.53 | 127m | 14.292 | 0 | — | — | 0 |
| Jazzy | IDN Live | ini jeji | 1 Jan 2027, 22.02 | 63m | 6.579 | 0 | — | — | 0 |
| Eli | IDN Live | Annyeong | 1 Jan 2027, 18.53 | 22m | 1.991 | 0 | — | — | 0 |
| Bella | IDN Live | Hellooo | 1 Jan 2027, 18.30 | 46m | 3.542 | 0 | — | — | 0 |
| Kathrina | IDN Live | jajan | 1 Jan 2027, 16.20 | 38m | 12.426 | 0 | — | — | 0 |
| Christy | IDN Live | Wedeh | 1 Jan 2027, 16.17 | 40m | 16.880 | 0 | — | — | 0 |
| Marsha | IDN Live | Ayo ngobrol bareng! | 1 Jan 2027, 16.15 | 64m | 21.060 | 0 | — | — | 0 |
| Jazzy | IDN Live | ini jeji | 1 Jan 2027, 14.27 | 64m | 4.062 | 0 | — | — | 0 |
| Rilly | IDN Live | GEREMMMM 2027  | 1 Jan 2027, 13.48 | 62m | 4.839 | 0 | — | — | 0 |

## Lisensi

Kode proyek ini menggunakan [MIT License](LICENSE). Lisensi ini tidak memberikan hak atas konten pihak ketiga, termasuk foto, video, merek, dan konten dari platform sumber.

---
Sumber: endpoint publik `api.idn.app/graphql` dan `showroom-live.com/api`. Proyek fans, tidak berafiliasi dengan JKT48, IDN, atau SHOWROOM.
