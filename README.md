# jkt48-recent

[AUTO] Riwayat live member JKT48 di **IDN Live** dan **SHOWROOM**, dipantau oleh program di GitHub Actions dengan jeda 30 detik setelah tiap siklus polling.
Data publik, bebas dipakai. Terakhir diperbarui: 9 Des 2026, 15.36 WIB.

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
| Mikaela | IDN Live | Ayo ngobrol bareng! | 9 Des 2026, 14.33 | 5.128 |
| Rilly | IDN Live | SMA CITOOO | 9 Des 2026, 14.33 | 3.972 |
| Bella | IDN Live | Hellooo | 9 Des 2026, 14.45 | 3.359 |
| Gita | IDN Live | Gits | 9 Des 2026, 15.16 | 1.838 |
| Aralie | IDN Live | absen dulu  | 9 Des 2026, 15.23 | 2.280 |
| Erine | IDN Live | hai | 9 Des 2026, 15.23 | 2.601 |
| Lana | IDN Live | Haii | 9 Des 2026, 15.29 | 810 |

## Live terakhir — Des 2026

| Member | Platform | Caption | Mulai (WIB) | Durasi | Penonton puncak | Gift | Gold / Poin | Star | Komentar |
|---|---|---|---|---|---|---|---|---|---|
| Michie | IDN Live | hihihi | 9 Des 2026, 14.23 | 34m | 5.438 | 0 | — | — | 0 |
| Gracie | IDN Live | hiii | 9 Des 2026, 13.44 | 75m | 5.586 | 0 | — | — | 0 |
| Lulu | IDN Live | hii | 9 Des 2026, 12.22 | 61m | 2.888 | 0 | — | — | 0 |
| Sona | IDN Live | makan | 9 Des 2026, 11.57 | 71m | 2.984 | 0 | — | — | 0 |
| Lia | IDN Live | Ayo ngobrol bareng! | 8 Des 2026, 19.28 | 48m | 2.022 | 0 | — | — | 0 |
| Lulu | IDN Live | mlm | 8 Des 2026, 19.07 | 60m | 4.017 | 0 | — | — | 0 |
| Cynthia | IDN Live | Ayo ngobrol bareng! | 8 Des 2026, 19.06 | 63m | 4.099 | 0 | — | — | 0 |
| Muthe | IDN Live | Hi | 8 Des 2026, 18.57 | 62m | 5.071 | 0 | — | — | 0 |
| Erine | IDN Live | hai | 8 Des 2026, 18.27 | 35m | 8.582 | 0 | — | — | 0 |
| Nayla | IDN Live | Hai | 8 Des 2026, 18.01 | 59m | 6.397 | 0 | — | — | 0 |
| Lana | IDN Live | Haii | 8 Des 2026, 17.53 | 64m | 9.589 | 0 | — | — | 0 |
| Ribka | IDN Live | P | 8 Des 2026, 17.50 | 63m | 10.842 | 0 | — | — | 0 |
| Erine | IDN Live | hai | 8 Des 2026, 17.46 | 38m | 13.375 | 0 | — | — | 0 |
| Aralie | IDN Live | absen dulu  | 8 Des 2026, 17.43 | 67m | 17.119 | 0 | — | — | 0 |
| Levi | IDN Live | Ayo ngobrol bareng! | 8 Des 2026, 17.43 | 62m | 12.716 | 0 | — | — | 0 |
| Raisha | IDN Live | Ayo ngobrol bareng! | 8 Des 2026, 17.00 | 37m | 1.985 | 0 | — | — | 0 |
| Oniel | IDN Live | sebelum vc😚 | 8 Des 2026, 16.24 | 63m | 4.976 | 0 | — | — | 0 |
| JKT48 | IDN Live | TEMEN MASAK EP.2 | 8 Des 2026, 15.57 | 93m | 11.904 | 0 | — | — | 0 |
| Jessi | IDN Live | helo | 8 Des 2026, 15.43 | 66m | 5.318 | 0 | — | — | 0 |
| Jessi | IDN Live | helo | 8 Des 2026, 15.39 | 0m | 0 | 0 | — | — | 0 |
| Marsha | IDN Live | Ayo ngobrol bareng! | 8 Des 2026, 15.07 | 32m | 5.194 | 0 | — | — | 0 |
| Marsha | IDN Live | Ayo ngobrol bareng! | 8 Des 2026, 14.54 | 12m | 3.785 | 0 | — | — | 0 |
| Greesel | IDN Live | helow | 8 Des 2026, 14.54 | 56m | 8.537 | 0 | — | — | 0 |
| Fritzy | IDN Live | HII | 8 Des 2026, 14.45 | 66m | 8.354 | 0 | — | — | 0 |
| Giaa | IDN Live | p | 8 Des 2026, 14.36 | 39m | 2.987 | 0 | — | — | 0 |
| Intan | IDN Live | p ulg | 8 Des 2026, 14.32 | 40m | 5.283 | 0 | — | — | 0 |
| Danella | IDN Live | yu | 8 Des 2026, 14.23 | 30m | 1.983 | 0 | — | — | 0 |
| Jemima | IDN Live | Ayo ngobrol bareng! | 8 Des 2026, 14.12 | 61m | 7.323 | 0 | — | — | 0 |
| Maxine | IDN Live | jreng | 8 Des 2026, 14.01 | 72m | 5.592 | 0 | — | — | 0 |
| Olla | IDN Live | Ayo ngobrol bareng! | 8 Des 2026, 13.14 | 87m | 7.984 | 0 | — | — | 0 |
| Danella | IDN Live | Ayo ngobrol bareng! | 7 Des 2026, 20.30 | 1m | 55 | 0 | — | — | 0 |
| Daisy | IDN Live | Hi | 7 Des 2026, 20.19 | 12m | 664 | 0 | — | — | 0 |
| Nala | IDN Live | HEI | 7 Des 2026, 20.17 | 15m | 4.221 | 0 | — | — | 0 |
| Anindya | IDN Live | hlo | 7 Des 2026, 20.14 | 17m | 2.682 | 0 | — | — | 0 |
| Delynn | IDN Live | yuk bobo yuk | 7 Des 2026, 20.05 | 26m | 6.601 | 0 | — | — | 0 |
| Lana | IDN Live | Haii | 7 Des 2026, 20.05 | 26m | 5.154 | 0 | — | — | 0 |
| Eli | IDN Live | Annyeong | 7 Des 2026, 19.53 | 38m | 4.145 | 0 | — | — | 0 |
| Eli | IDN Live | Annyeong | 7 Des 2026, 19.45 | 7m | 851 | 0 | — | — | 0 |
| Gita | IDN Live | Gits | 7 Des 2026, 18.32 | 61m | 6.008 | 0 | — | — | 0 |
| Gracie | IDN Live | hiii | 7 Des 2026, 18.30 | 79m | 6.930 | 0 | — | — | 0 |

## Lisensi

Kode proyek ini menggunakan [MIT License](LICENSE). Lisensi ini tidak memberikan hak atas konten pihak ketiga, termasuk foto, video, merek, dan konten dari platform sumber.

---
Sumber: endpoint publik `api.idn.app/graphql` dan `showroom-live.com/api`. Proyek fans, tidak berafiliasi dengan JKT48, IDN, atau SHOWROOM.
