# jkt48-recent

[AUTO] Riwayat live member JKT48 di **IDN Live** dan **SHOWROOM**, dipantau oleh program di GitHub Actions dengan jeda 30 detik setelah tiap siklus polling.
Data publik, bebas dipakai. Terakhir diperbarui: 2 Des 2026, 18.52 WIB.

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
| Michie | IDN Live | hi | 2 Des 2026, 17.54 | 15.083 |
| Lia | IDN Live | Ayo ngobrol bareng! | 2 Des 2026, 18.02 | 5.269 |
| Ella | IDN Live | yey | 2 Des 2026, 18.02 | 8.782 |
| Indah | IDN Live | Ayo ngobrol bareng! | 2 Des 2026, 18.36 | 4.114 |
| Delynn | IDN Live | HAI | 2 Des 2026, 18.38 | 5.355 |
| Levi | IDN Live | hai | 2 Des 2026, 18.40 | 2.233 |
| Lulu | IDN Live | hii | 2 Des 2026, 18.42 | 1.382 |
| JKT48 | IDN Live | KIRA-KIRA GIRLS - 2026/12/02 | 2 Des 2026, 18.43 | 273 |

## Live terakhir — Des 2026

| Member | Platform | Caption | Mulai (WIB) | Durasi | Penonton puncak | Gift | Gold / Poin | Star | Komentar |
|---|---|---|---|---|---|---|---|---|---|
| Lulu | IDN Live | hii | 2 Des 2026, 18.38 | 0m | 1 | 0 | — | — | 0 |
| Ribka | IDN Live | P | 2 Des 2026, 17.59 | 36m | 6.500 | 0 | — | — | 0 |
| Lily | IDN Live | Haii makan | 2 Des 2026, 17.53 | 37m | 10.459 | 0 | — | — | 0 |
| Aralie | IDN Live | absen dulu  | 2 Des 2026, 17.29 | 64m | 12.907 | 0 | — | — | 0 |
| Erine | IDN Live | hai | 2 Des 2026, 17.29 | 64m | 16.291 | 0 | — | — | 0 |
| Olla | IDN Live | Ayo ngobrol bareng! | 2 Des 2026, 17.27 | 66m | 8.009 | 0 | — | — | 0 |
| Greesel | IDN Live | helow | 2 Des 2026, 17.26 | 65m | 10.324 | 0 | — | — | 0 |
| Lana | IDN Live | Haii | 2 Des 2026, 17.02 | 75m | 9.657 | 0 | — | — | 0 |
| Daisy | IDN Live | Hi | 2 Des 2026, 16.53 | 33m | 1.585 | 0 | — | — | 0 |
| Gita | IDN Live | Gits | 2 Des 2026, 16.47 | 63m | 5.776 | 0 | — | — | 0 |
| Eli | IDN Live | Letsgow | 2 Des 2026, 16.46 | 67m | 4.840 | 0 | — | — | 0 |
| Muthe | IDN Live | Hi | 2 Des 2026, 16.18 | 61m | 5.496 | 0 | — | — | 0 |
| Oniel | IDN Live | saya kembali | 2 Des 2026, 16.15 | 62m | 6.257 | 0 | — | — | 0 |
| Gracie | IDN Live | hiii | 2 Des 2026, 15.58 | 70m | 5.941 | 0 | — | — | 0 |
| Lyn | IDN Live | Ayo ngobrol bareng! | 2 Des 2026, 15.21 | 62m | 2.400 | 0 | — | — | 0 |
| Muthe | IDN Live | Hi | 1 Des 2026, 23.13 | 11m | 749 | 0 | — | — | 0 |
| Danella | IDN Live | Ayo ngobrol bareng! | 1 Des 2026, 22.56 | 28m | 862 | 0 | — | — | 0 |
| Ribka | IDN Live | P | 1 Des 2026, 22.55 | 29m | 2.269 | 0 | — | — | 0 |
| Ekin | IDN Live | hai | 1 Des 2026, 22.54 | 30m | 3.526 | 0 | — | — | 0 |
| Giaa | IDN Live | p  | 1 Des 2026, 22.41 | 43m | 1.521 | 0 | — | — | 0 |
| Sona | IDN Live | yayyy | 1 Des 2026, 22.01 | 29m | 2.317 | 0 | — | — | 0 |
| Delynn | IDN Live | HAI | 1 Des 2026, 21.59 | 85m | 12.260 | 0 | — | — | 0 |
| Jemima | IDN Live | Ayo ngobrol bareng! | 1 Des 2026, 21.53 | 64m | 5.808 | 0 | — | — | 0 |
| Heidi | IDN Live | malemm | 1 Des 2026, 21.21 | 77m | 3.530 | 0 | — | — | 0 |
| Jessi | IDN Live | josjis | 1 Des 2026, 21.09 | 68m | 5.830 | 0 | — | — | 0 |
| Lyn | IDN Live | Ayo ngobrol bareng! | 1 Des 2026, 21.00 | 3m | 280 | 0 | — | — | 0 |
| Marsha | IDN Live | Plisss | 1 Des 2026, 20.47 | 30m | 7.367 | 0 | — | — | 0 |
| Daisy | IDN Live | Hi | 1 Des 2026, 20.09 | 67m | 2.888 | 0 | — | — | 0 |
| Ralyne | IDN Live | HAIII | 1 Des 2026, 19.55 | 65m | 3.712 | 0 | — | — | 0 |
| Lulu | IDN Live | mlm | 1 Des 2026, 19.41 | 62m | 4.416 | 0 | — | — | 0 |
| Gracie | IDN Live | hiii | 1 Des 2026, 18.36 | 63m | 7.951 | 0 | — | — | 0 |
| Anindya | IDN Live | Ayo ngobrol bareng! | 1 Des 2026, 18.33 | 60m | 6.029 | 0 | — | — | 0 |
| Lily | IDN Live | Ha | 1 Des 2026, 18.29 | 34m | 10.403 | 0 | — | — | 0 |
| Anindya | IDN Live | Ayo ngobrol bareng! | 1 Des 2026, 18.26 | 7m | 847 | 0 | — | — | 0 |
| Cynthia | IDN Live | Ayo ngobrol bareng! | 1 Des 2026, 18.25 | 64m | 7.780 | 0 | — | — | 0 |
| Lana | IDN Live | Haii | 1 Des 2026, 18.25 | 37m | 6.838 | 0 | — | — | 0 |
| Nayla | IDN Live | Hai | 1 Des 2026, 18.25 | 73m | 7.051 | 0 | — | — | 0 |
| Michie | IDN Live | hi | 1 Des 2026, 18.24 | 62m | 14.194 | 0 | — | — | 0 |
| Indah | IDN Live | Ayo ngobrol bareng! | 1 Des 2026, 18.24 | 60m | 10.962 | 0 | — | — | 0 |
| Maxine | IDN Live | hii | 1 Des 2026, 18.00 | 103m | 8.584 | 0 | — | — | 0 |

## Lisensi

Kode proyek ini menggunakan [MIT License](LICENSE). Lisensi ini tidak memberikan hak atas konten pihak ketiga, termasuk foto, video, merek, dan konten dari platform sumber.

---
Sumber: endpoint publik `api.idn.app/graphql` dan `showroom-live.com/api`. Proyek fans, tidak berafiliasi dengan JKT48, IDN, atau SHOWROOM.
