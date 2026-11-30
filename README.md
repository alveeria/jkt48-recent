# jkt48-recent

[AUTO] Riwayat live member JKT48 di **IDN Live** dan **SHOWROOM**, dipantau oleh program di GitHub Actions dengan jeda 30 detik setelah tiap siklus polling.
Data publik, bebas dipakai. Terakhir diperbarui: 30 Nov 2026, 20.03 WIB.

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
| `data/recent/YYYY-MM.json` | Arsip bulan UTC berjalan, contoh [`2026-11.json`](https://raw.githubusercontent.com/alveeria/jkt48-recent/main/data/recent/2026-11.json) |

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
| Fera | IDN Live | Ayo masuk | 30 Nov 2026, 19.00 | 3.916 |
| Fahira | IDN Live | ada apa??? | 30 Nov 2026, 19.01 | 6.222 |
| Gita | IDN Live | Gits | 30 Nov 2026, 19.09 | 5.846 |
| Rara | IDN Live | Hallloo | 30 Nov 2026, 19.26 | 1.319 |
| Danella | IDN Live | Ayo ngobrol bareng! | 30 Nov 2026, 19.26 | 2.354 |
| Daisy | IDN Live | Hi | 30 Nov 2026, 19.26 | 2.057 |
| Ralyne | IDN Live | HAIII | 30 Nov 2026, 19.58 | 246 |
| Eli | IDN Live | Letsgow | 30 Nov 2026, 19.59 | 190 |
| Jazzy | IDN Live | simer simer | 30 Nov 2026, 20.01 | 164 |

## Live terakhir — Nov 2026

| Member | Platform | Caption | Mulai (WIB) | Durasi | Penonton puncak | Gift | Gold / Poin | Star | Komentar |
|---|---|---|---|---|---|---|---|---|---|
| Erine | IDN Live | hai | 30 Nov 2026, 18.44 | 64m | 17.500 | 0 | — | — | 0 |
| Ribka | IDN Live | P | 30 Nov 2026, 18.40 | 69m | 11.894 | 0 | — | — | 0 |
| Maxine | IDN Live | shimmer shimmer | 30 Nov 2026, 18.00 | 72m | 6.415 | 0 | — | — | 0 |
| Olla | IDN Live | Ayo ngobrol bareng! | 30 Nov 2026, 17.42 | 65m | 4.664 | 0 | — | — | 0 |
| Bella | IDN Live | Hellooo | 30 Nov 2026, 16.30 | 64m | 3.077 | 0 | — | — | 0 |
| Aralie | IDN Live | absen dulu  | 30 Nov 2026, 15.39 | 61m | 8.132 | 0 | — | — | 0 |
| Oniel | IDN Live | saya kembali | 30 Nov 2026, 15.10 | 69m | 6.259 | 0 | — | — | 0 |
| Maira | IDN Live | Ayo ngobrol bareng! | 30 Nov 2026, 14.46 | 75m | 4.389 | 0 | — | — | 0 |
| Virgi | IDN Live | iya | 30 Nov 2026, 14.45 | 75m | 4.963 | 0 | — | — | 0 |
| Lia | IDN Live | Ayo ngobrol bareng! | 30 Nov 2026, 12.16 | 23m | 1.683 | 0 | — | — | 0 |
| Muthe | IDN Live | Hi | 30 Nov 2026, 09.01 | 62m | 2.578 | 0 | — | — | 0 |
| Eli | IDN Live | Letsgow | 29 Nov 2026, 20.43 | 36m | 2.295 | 0 | — | — | 0 |
| Raisha | IDN Live | Ayo ngobrol bareng! | 29 Nov 2026, 19.37 | 66m | 4.804 | 0 | — | — | 0 |
| Raisha | IDN Live | Ayo ngobrol bareng! | 29 Nov 2026, 19.34 | 2m | 123 | 0 | — | — | 0 |
| Ribka | IDN Live | P | 29 Nov 2026, 19.30 | 64m | 5.829 | 0 | — | — | 0 |
| Lulu | IDN Live | mlm | 29 Nov 2026, 19.08 | 31m | 2.188 | 0 | — | — | 0 |
| JKT48 | IDN Live | KIRA-KIRA GIRLS - 2026/11/29 | 29 Nov 2026, 18.45 | 141m | 1.540 | 0 | — | — | 0 |
| Lyn | IDN Live | Ayo ngobrol bareng! | 29 Nov 2026, 18.07 | 63m | 3.602 | 0 | — | — | 0 |
| Lia | IDN Live | Ayo ngobrol bareng! | 29 Nov 2026, 09.18 | 35m | 1.960 | 0 | — | — | 0 |
| Daisy | IDN Live | Hi | 29 Nov 2026, 08.13 | 60m | 2.839 | 0 | — | — | 0 |
| Indah | IDN Live | Ayo ngobrol bareng! | 29 Nov 2026, 07.33 | 62m | 4.846 | 0 | — | — | 0 |
| Nayla | IDN Live | (^^) | 28 Nov 2026, 21.16 | 69m | 5.383 | 0 | — | — | 0 |
| Indah | IDN Live | Ayo ngobrol bareng! | 28 Nov 2026, 20.50 | 51m | 12.595 | 0 | — | — | 0 |
| Anindya | IDN Live | hlo | 28 Nov 2026, 20.50 | 32m | 6.478 | 0 | — | — | 0 |
| Lulu | IDN Live | p | 28 Nov 2026, 17.18 | 32m | 2.251 | 0 | — | — | 0 |
| Mikaela | IDN Live | Ayo ngobrol bareng! | 28 Nov 2026, 16.28 | 61m | 3.044 | 0 | — | — | 0 |
| Raisha | IDN Live | Ayo ngobrol bareng! | 28 Nov 2026, 16.12 | 112m | 6.202 | 0 | — | — | 0 |
| JKT48 | IDN Live | JKT48 2nd Generation Special Stage | 28 Nov 2026, 15.44 | 167m | 3.593 | 0 | — | — | 0 |
| Levi | IDN Live | hai | 28 Nov 2026, 14.33 | 0m | 7 | 0 | — | — | 0 |
| Gita | IDN Live | Gits | 28 Nov 2026, 14.20 | 14m | 1.441 | 0 | — | — | 0 |
| Sona | IDN Live | maaf ngaret | 28 Nov 2026, 14.13 | 21m | 727 | 0 | — | — | 0 |
| Rilly | IDN Live | Yassssss | 28 Nov 2026, 13.45 | 48m | 1.368 | 0 | — | — | 0 |
| Rara | IDN Live | Hallloo | 28 Nov 2026, 12.47 | 64m | 1.761 | 0 | — | — | 0 |
| Carissa | IDN Live | Temenin mek ap 😼 | 28 Nov 2026, 12.29 | 77m | 2.637 | 0 | — | — | 0 |
| Lia | IDN Live | Ayo ngobrol bareng! | 28 Nov 2026, 11.54 | 64m | 3.659 | 0 | — | — | 0 |
| Lily | IDN Live | Hii | 28 Nov 2026, 11.32 | 49m | 14.452 | 0 | — | — | 0 |
| Daisy | IDN Live | Hi | 28 Nov 2026, 11.18 | 65m | 7.462 | 0 | — | — | 0 |
| Olla | IDN Live | Ayo ngobrol bareng! | 28 Nov 2026, 10.00 | 48m | 4.106 | 0 | — | — | 0 |
| Olla | IDN Live | Ayo ngobrol bareng! | 28 Nov 2026, 09.22 | 37m | 3.701 | 0 | — | — | 0 |
| Jessi | IDN Live | josjis | 28 Nov 2026, 09.21 | 68m | 8.066 | 0 | — | — | 0 |

## Lisensi

Kode proyek ini menggunakan [MIT License](LICENSE). Lisensi ini tidak memberikan hak atas konten pihak ketiga, termasuk foto, video, merek, dan konten dari platform sumber.

---
Sumber: endpoint publik `api.idn.app/graphql` dan `showroom-live.com/api`. Proyek fans, tidak berafiliasi dengan JKT48, IDN, atau SHOWROOM.
