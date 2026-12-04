# jkt48-recent

[AUTO] Riwayat live member JKT48 di **IDN Live** dan **SHOWROOM**, dipantau oleh program di GitHub Actions dengan jeda 30 detik setelah tiap siklus polling.
Data publik, bebas dipakai. Terakhir diperbarui: 4 Des 2026, 20.23 WIB.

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
| JKT48 | IDN Live | Cara Meminum Ramune - 2026/12/04 | 4 Des 2026, 18.44 | 632 |
| Mikaela | IDN Live | Ayo ngobrol bareng! | 4 Des 2026, 19.25 | 4.867 |
| Maxine | IDN Live | iketdua | 4 Des 2026, 19.30 | 3.224 |
| Giaa | IDN Live | makan  | 4 Des 2026, 19.42 | 1.790 |
| Ralyne | IDN Live | HAIII | 4 Des 2026, 19.56 | 1.394 |
| Delynn | IDN Live | Malam  | 4 Des 2026, 20.00 | 5.055 |
| Fera | IDN Live | Ayo masuk | 4 Des 2026, 20.03 | 788 |
| Jazzy | IDN Live | 🥷🥷🥷 | 4 Des 2026, 20.13 | 578 |
| Fahira | IDN Live | ada apa??? | 4 Des 2026, 20.18 | 354 |

## Live terakhir — Des 2026

| Member | Platform | Caption | Mulai (WIB) | Durasi | Penonton puncak | Gift | Gold / Poin | Star | Komentar |
|---|---|---|---|---|---|---|---|---|---|
| Lulu | IDN Live | hii | 4 Des 2026, 18.19 | 62m | 4.995 | 0 | — | — | 0 |
| Aralie | IDN Live | absen dulu  | 4 Des 2026, 18.11 | 33m | 7.291 | 0 | — | — | 0 |
| Ribka | IDN Live | Ayo ngobrol bareng! | 4 Des 2026, 17.27 | 64m | 11.039 | 0 | — | — | 0 |
| Levi | IDN Live | Ayo ngobrol bareng! | 4 Des 2026, 17.26 | 62m | 8.529 | 0 | — | — | 0 |
| Danella | IDN Live | Ayo ngobrol bareng! | 4 Des 2026, 17.26 | 62m | 4.665 | 0 | — | — | 0 |
| Muthe | IDN Live | Hi | 4 Des 2026, 17.26 | 62m | 10.426 | 0 | — | — | 0 |
| Daisy | IDN Live | Hi | 4 Des 2026, 17.12 | 66m | 4.811 | 0 | — | — | 0 |
| Lyn | IDN Live | Ayo ngobrol bareng! | 4 Des 2026, 17.10 | 64m | 4.752 | 0 | — | — | 0 |
| Erine | IDN Live | hai | 4 Des 2026, 16.44 | 77m | 17.915 | 0 | — | — | 0 |
| Fritzy | IDN Live | hiii  | 4 Des 2026, 16.42 | 80m | 15.006 | 0 | — | — | 0 |
| Lana | IDN Live | Haii | 4 Des 2026, 15.21 | 61m | 6.205 | 0 | — | — | 0 |
| Ekin | IDN Live | sm kak intann | 4 Des 2026, 15.02 | 64m | 6.869 | 0 | — | — | 0 |
| Jemima | IDN Live | Ayo ngobrol bareng! | 4 Des 2026, 15.02 | 63m | 6.813 | 0 | — | — | 0 |
| Intan | IDN Live | grwm | 4 Des 2026, 15.00 | 67m | 7.023 | 0 | — | — | 0 |
| Eli | IDN Live | Annyeong | 3 Des 2026, 23.06 | 56m | 7.821 | 0 | — | — | 0 |
| Nayla | IDN Live | (^^) | 3 Des 2026, 22.57 | 64m | 2.965 | 0 | — | — | 0 |
| Nachia | IDN Live | Ayo ngobrol bareng! | 3 Des 2026, 22.55 | 65m | 7.300 | 0 | — | — | 0 |
| Giaa | IDN Live | p  | 3 Des 2026, 22.34 | 69m | 2.286 | 0 | — | — | 0 |
| Mikaela | IDN Live | Ayo ngobrol bareng! | 3 Des 2026, 22.32 | 65m | 4.168 | 0 | — | — | 0 |
| Trisha | IDN Live | haai | 3 Des 2026, 22.17 | 74m | 9.257 | 0 | — | — | 0 |
| Rilly | IDN Live | Laipuuuuu | 3 Des 2026, 22.01 | 63m | 4.203 | 0 | — | — | 0 |
| Ekin | IDN Live | Sama Rilly dan kakak2 | 3 Des 2026, 22.00 | 63m | 10.199 | 0 | — | — | 0 |
| Gracie | IDN Live | hiii | 3 Des 2026, 21.59 | 65m | 6.049 | 0 | — | — | 0 |
| Olla | IDN Live | Ayo ngobrol bareng! | 3 Des 2026, 21.56 | 65m | 10.494 | 0 | — | — | 0 |
| Marsha | IDN Live | Haiiiuuu | 3 Des 2026, 21.55 | 65m | 11.167 | 0 | — | — | 0 |
| Greesel | IDN Live | helow | 3 Des 2026, 21.54 | 61m | 9.252 | 0 | — | — | 0 |
| Jemima | IDN Live | Ayo ngobrol bareng! | 3 Des 2026, 21.52 | 74m | 6.905 | 0 | — | — | 0 |
| Gita | IDN Live | Gits | 3 Des 2026, 21.52 | 62m | 10.138 | 0 | — | — | 0 |
| Anindya | IDN Live | hlo | 3 Des 2026, 21.35 | 64m | 6.112 | 0 | — | — | 0 |
| Anindya | IDN Live | hlo | 3 Des 2026, 21.30 | 2m | 111 | 0 | — | — | 0 |
| Carissa | IDN Live | Poni reveal 🤭✌🏻 | 3 Des 2026, 21.14 | 107m | 6.993 | 0 | — | — | 0 |
| Lulu | IDN Live | mlm | 3 Des 2026, 21.12 | 60m | 6.850 | 0 | — | — | 0 |
| Erine | IDN Live | hai | 3 Des 2026, 21.07 | 62m | 14.963 | 0 | — | — | 0 |
| Sona | IDN Live | eh muncul lagi | 3 Des 2026, 21.04 | 79m | 5.631 | 0 | — | — | 0 |
| Levi | IDN Live | hai | 3 Des 2026, 21.00 | 64m | 8.293 | 0 | — | — | 0 |
| Ribka | IDN Live | P | 3 Des 2026, 20.57 | 66m | 10.266 | 0 | — | — | 0 |
| Raisha | IDN Live | Ayo ngobrol bareng! | 3 Des 2026, 20.57 | 65m | 6.882 | 0 | — | — | 0 |
| Jazzy | IDN Live | oi | 3 Des 2026, 20.52 | 67m | 4.751 | 0 | — | — | 0 |
| Fera | IDN Live | Ayo masuk | 3 Des 2026, 20.50 | 20m | 1.078 | 0 | — | — | 0 |
| Lana | IDN Live | Haii | 3 Des 2026, 20.09 | 71m | 7.048 | 0 | — | — | 0 |

## Lisensi

Kode proyek ini menggunakan [MIT License](LICENSE). Lisensi ini tidak memberikan hak atas konten pihak ketiga, termasuk foto, video, merek, dan konten dari platform sumber.

---
Sumber: endpoint publik `api.idn.app/graphql` dan `showroom-live.com/api`. Proyek fans, tidak berafiliasi dengan JKT48, IDN, atau SHOWROOM.
