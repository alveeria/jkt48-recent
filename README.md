# jkt48-recent

[AUTO] Riwayat live member JKT48 di **IDN Live** dan **SHOWROOM**, dipantau oleh program di GitHub Actions dengan jeda 30 detik setelah tiap siklus polling.
Data publik, bebas dipakai. Terakhir diperbarui: 15 Des 2026, 12.33 WIB.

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
| Fera | IDN Live | Ayo masuk | 15 Des 2026, 11.31 | 3.038 |
| Sona | IDN Live | yeay | 15 Des 2026, 11.50 | 2.591 |
| Maxine | IDN Live | lanjut | 15 Des 2026, 12.00 | 2.350 |
| Fahira | IDN Live | Siapa yaah? | 15 Des 2026, 12.02 | 1.889 |
| Danella | IDN Live | pulang kuliah | 15 Des 2026, 12.21 | 600 |
| Daisy | IDN Live | hiii | 15 Des 2026, 12.22 | 394 |
| Elin | IDN Live | Hai | 15 Des 2026, 12.32 | 48 |

## Live terakhir — Des 2026

| Member | Platform | Caption | Mulai (WIB) | Durasi | Penonton puncak | Gift | Gold / Poin | Star | Komentar |
|---|---|---|---|---|---|---|---|---|---|
| Jemima | IDN Live | Ayo ngobrol bareng! | 14 Des 2026, 20.19 | 4m | 447 | 0 | — | — | 0 |
| Rara | IDN Live | Yap | 14 Des 2026, 20.10 | 13m | 773 | 0 | — | — | 0 |
| Heidi | IDN Live | temenin | 14 Des 2026, 20.01 | 22m | 1.923 | 0 | — | — | 0 |
| Ralyne | IDN Live | HAIII | 14 Des 2026, 19.58 | 25m | 2.424 | 0 | — | — | 0 |
| Gita | IDN Live | Gits | 14 Des 2026, 19.30 | 53m | 6.617 | 0 | — | — | 0 |
| Intan | IDN Live | tmnin cewe cntik | 14 Des 2026, 19.13 | 70m | 11.286 | 0 | — | — | 0 |
| Danella | IDN Live | Ayo ngobrol bareng! | 14 Des 2026, 18.41 | 67m | 4.644 | 0 | — | — | 0 |
| Jessi | IDN Live | p | 14 Des 2026, 18.25 | 77m | 7.057 | 0 | — | — | 0 |
| Fera | IDN Live | Ayo masuk | 14 Des 2026, 17.01 | 64m | 3.995 | 0 | — | — | 0 |
| Fahira | IDN Live | ada apa??? | 14 Des 2026, 16.32 | 80m | 5.337 | 0 | — | — | 0 |
| Lily | IDN Live | Haii | 14 Des 2026, 16.16 | 32m | 6.069 | 0 | — | — | 0 |
| Maxine | SHOWROOM |  | 14 Des 2026, 15.38 | 14m | 1.487 | 501 | 4.366 | 108 | 679 |
| Maxine | IDN Live | haaaaii | 14 Des 2026, 15.01 | 35m | 4.939 | 0 | — | — | 0 |
| Bella | IDN Live | Hellooo | 14 Des 2026, 14.32 | 66m | 3.951 | 0 | — | — | 0 |
| Lyn | IDN Live | hi | 14 Des 2026, 00.33 | 30m | 768 | 0 | — | — | 0 |
| Danella | IDN Live | Ayo ngobrol bareng! | 14 Des 2026, 00.07 | 69m | 1.393 | 0 | — | — | 0 |
| Daisy | IDN Live | Hellowww | 13 Des 2026, 12.12 | 62m | 3.267 | 0 | — | — | 0 |
| Cynthia | IDN Live | Ayo ngobrol bareng! | 13 Des 2026, 12.08 | 58m | 5.496 | 0 | — | — | 0 |
| Gracie | IDN Live | hiii | 13 Des 2026, 11.15 | 63m | 6.287 | 0 | — | — | 0 |
| Aralie | IDN Live | absen dulu  | 13 Des 2026, 10.57 | 34m | 6.907 | 0 | — | — | 0 |
| Mikaela | IDN Live | Ayo ngobrol bareng! | 13 Des 2026, 10.20 | 68m | 5.787 | 0 | — | — | 0 |
| Indah | IDN Live | Ayo ngobrol bareng! | 13 Des 2026, 09.42 | 59m | 5.671 | 0 | — | — | 0 |
| Levi | IDN Live | Ayo ngobrol bareng! | 11 Des 2026, 15.54 | 5m | 349 | 0 | — | — | 0 |
| Maira | IDN Live | Ayo ngobrol bareng! | 11 Des 2026, 15.36 | 22m | 1.179 | 0 | — | — | 0 |
| Gita | IDN Live | Gits | 11 Des 2026, 15.22 | 36m | 2.767 | 0 | — | — | 0 |
| Ralyne | IDN Live | HAIII | 11 Des 2026, 14.48 | 63m | 2.801 | 0 | — | — | 0 |
| Elin | IDN Live | Hai | 11 Des 2026, 13.45 | 65m | 2.059 | 0 | — | — | 0 |
| Fera | IDN Live | Ayo masuk | 11 Des 2026, 13.26 | 35m | 1.517 | 0 | — | — | 0 |
| Fritzy | IDN Live | GRWM | 11 Des 2026, 13.07 | 82m | 5.964 | 0 | — | — | 0 |
| Sona | IDN Live | siyu kkg!  | 11 Des 2026, 12.46 | 42m | 2.885 | 0 | — | — | 0 |
| Michie | IDN Live | grwm tipis | 11 Des 2026, 12.29 | 36m | 4.482 | 0 | — | — | 0 |
| Aralie | IDN Live | absen dulu  | 11 Des 2026, 11.52 | 61m | 5.778 | 0 | — | — | 0 |
| Anindya | IDN Live | hlo | 10 Des 2026, 20.44 | 61m | 5.105 | 0 | — | — | 0 |
| Cynthia | IDN Live | Ayo ngobrol bareng! | 10 Des 2026, 20.41 | 64m | 5.457 | 0 | — | — | 0 |
| Delynn | IDN Live | Hi  | 10 Des 2026, 20.37 | 34m | 5.211 | 0 | — | — | 0 |
| Michie | IDN Live | hihihi | 10 Des 2026, 20.09 | 60m | 9.515 | 0 | — | — | 0 |
| Gracie | IDN Live | hiii | 10 Des 2026, 20.01 | 63m | 7.268 | 0 | — | — | 0 |
| Indah | IDN Live | Ayo ngobrol bareng! | 10 Des 2026, 19.02 | 61m | 6.336 | 0 | — | — | 0 |
| Gita | IDN Live | Gits | 10 Des 2026, 19.01 | 61m | 5.328 | 0 | — | — | 0 |
| Oniel | IDN Live | sebelum vc😚 | 10 Des 2026, 19.01 | 60m | 6.176 | 0 | — | — | 0 |

## Lisensi

Kode proyek ini menggunakan [MIT License](LICENSE). Lisensi ini tidak memberikan hak atas konten pihak ketiga, termasuk foto, video, merek, dan konten dari platform sumber.

---
Sumber: endpoint publik `api.idn.app/graphql` dan `showroom-live.com/api`. Proyek fans, tidak berafiliasi dengan JKT48, IDN, atau SHOWROOM.
