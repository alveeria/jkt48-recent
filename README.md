# jkt48-recent

[AUTO] Riwayat live member JKT48 di **IDN Live** dan **SHOWROOM**, dipantau oleh program di GitHub Actions dengan jeda 30 detik setelah tiap siklus polling.
Data publik, bebas dipakai. Terakhir diperbarui: 7 Des 2026, 16.10 WIB.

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
| Fera | IDN Live | Ayo masuk | 7 Des 2026, 15.07 | 6.231 |
| Aralie | IDN Live | absen dulu  | 7 Des 2026, 15.11 | 16.569 |
| Levi | IDN Live | Ayo ngobrol bareng! | 7 Des 2026, 15.11 | 10.729 |
| Erine | IDN Live | hai | 7 Des 2026, 15.11 | 16.767 |
| Mikaela | IDN Live | Ayo ngobrol bareng! | 7 Des 2026, 15.17 | 4.226 |
| Lyn | IDN Live | hi | 7 Des 2026, 15.40 | 1.417 |
| Ralyne | IDN Live | HAIII | 7 Des 2026, 15.54 | 996 |
| Bella | IDN Live | Hellooo | 7 Des 2026, 15.57 | 1.128 |
| Sona | IDN Live | haloooo | 7 Des 2026, 16.00 | 622 |
| Jazzy | IDN Live | jeji pokonya | 7 Des 2026, 16.02 | 449 |

## Live terakhir — Des 2026

| Member | Platform | Caption | Mulai (WIB) | Durasi | Penonton puncak | Gift | Gold / Poin | Star | Komentar |
|---|---|---|---|---|---|---|---|---|---|
| Michie | IDN Live | wow | 7 Des 2026, 15.03 | 33m | 8.333 | 0 | — | — | 0 |
| Lia | IDN Live | Ayo ngobrol bareng! | 7 Des 2026, 14.30 | 63m | 5.715 | 0 | — | — | 0 |
| Oniel | IDN Live | sebelum vc😚 | 7 Des 2026, 13.54 | 67m | 6.541 | 0 | — | — | 0 |
| Muthe | IDN Live | Hi | 7 Des 2026, 10.55 | 60m | 4.458 | 0 | — | — | 0 |
| Intan | IDN Live | ngapain keekk | 7 Des 2026, 09.39 | 81m | 5.570 | 0 | — | — | 0 |
| Raisha | IDN Live | Ayo ngobrol bareng! | 6 Des 2026, 23.55 | 68m | 2.988 | 0 | — | — | 0 |
| Erine | IDN Live | hai | 6 Des 2026, 23.47 | 64m | 8.053 | 0 | — | — | 0 |
| Danella | IDN Live | Ayo ngobrol bareng! | 6 Des 2026, 18.10 | 349m | 3.115 | 0 | — | — | 0 |
| Jessi | IDN Live | hi | 6 Des 2026, 18.08 | 26m | 2.389 | 0 | — | — | 0 |
| Daisy | IDN Live | Ayo ngobrol bareng! | 6 Des 2026, 18.08 | 356m | 4.032 | 0 | — | — | 0 |
| Elin | IDN Live | Hai | 6 Des 2026, 17.49 | 64m | 3.105 | 0 | — | — | 0 |
| Indah | IDN Live | Ayo ngobrol bareng! | 6 Des 2026, 17.41 | 60m | 7.317 | 0 | — | — | 0 |
| Anindya | IDN Live | hlo | 6 Des 2026, 17.41 | 60m | 5.969 | 0 | — | — | 0 |
| Ella | IDN Live | yey | 6 Des 2026, 17.31 | 62m | 6.587 | 0 | — | — | 0 |
| Michie | IDN Live | wow | 6 Des 2026, 16.27 | 31m | 3.164 | 0 | — | — | 0 |
| JKT48 | IDN Live | KIRA-KIRA GIRLS - 2026/12/06 | 6 Des 2026, 15.45 | 144m | 422 | 0 | — | — | 0 |
| Aralie | IDN Live | absen dulu  | 6 Des 2026, 15.13 | 63m | 12.100 | 0 | — | — | 0 |
| Levi | IDN Live | Ayo ngobrol bareng! | 6 Des 2026, 15.13 | 62m | 8.759 | 0 | — | — | 0 |
| Lyn | IDN Live | Ayo ngobrol bareng! | 6 Des 2026, 14.54 | 63m | 3.940 | 0 | — | — | 0 |
| Delynn | IDN Live | GRWM | 6 Des 2026, 14.22 | 77m | 13.219 | 0 | — | — | 0 |
| Fera | IDN Live | Ayo masuk | 6 Des 2026, 14.05 | 39m | 2.702 | 0 | — | — | 0 |
| Lia | IDN Live | Ayo ngobrol bareng! | 6 Des 2026, 13.59 | 77m | 6.797 | 0 | — | — | 0 |
| Nala | IDN Live | Ayo ngobrol bareng! | 6 Des 2026, 13.48 | 63m | 11.327 | 0 | — | — | 0 |
| Cynthia | IDN Live | Ayo ngobrol bareng! | 5 Des 2026, 23.47 | 34m | 2.274 | 0 | — | — | 0 |
| Nayla | IDN Live | Malam | 5 Des 2026, 23.39 | 71m | 2.911 | 0 | — | — | 0 |
| Eli | IDN Live | Annyeong | 5 Des 2026, 23.09 | 108m | 4.622 | 0 | — | — | 0 |
| Ralyne | IDN Live | HAIII | 5 Des 2026, 19.57 | 13m | 654 | 0 | — | — | 0 |
| Fahira | IDN Live | ada apa??? | 5 Des 2026, 19.06 | 64m | 4.568 | 0 | — | — | 0 |
| JKT48 | IDN Live | Pertaruhan Cinta - 2026/12/05 | 5 Des 2026, 18.49 | 81m | 1.149 | 0 | — | — | 0 |
| Kathrina | IDN Live | temenin pergi | 5 Des 2026, 18.30 | 62m | 6.450 | 0 | — | — | 0 |
| Cynthia | IDN Live | Ayo ngobrol bareng! | 5 Des 2026, 16.44 | 31m | 2.945 | 0 | — | — | 0 |
| Cynthia | IDN Live | Ayo ngobrol bareng! | 5 Des 2026, 16.42 | 1m | 114 | 0 | — | — | 0 |
| Lyn | IDN Live | Ayo ngobrol bareng! | 5 Des 2026, 16.41 | 38m | 3.008 | 0 | — | — | 0 |
| Lia | IDN Live | Ayo ngobrol bareng! | 5 Des 2026, 16.38 | 64m | 4.678 | 0 | — | — | 0 |
| Daisy | IDN Live | Ayo ngobrol bareng! | 5 Des 2026, 16.21 | 8m | 402 | 0 | — | — | 0 |
| Nala | IDN Live | HEI | 5 Des 2026, 15.43 | 50m | 11.827 | 0 | — | — | 0 |
| Lana | IDN Live | Haii | 5 Des 2026, 15.32 | 109m | 14.820 | 0 | — | — | 0 |
| Delynn | IDN Live | HAI | 5 Des 2026, 15.28 | 68m | 15.848 | 0 | — | — | 0 |
| Indah | IDN Live | Ayo ngobrol bareng! | 5 Des 2026, 15.28 | 66m | 14.415 | 0 | — | — | 0 |
| Marsha | IDN Live | Plisss | 5 Des 2026, 15.28 | 66m | 14.850 | 0 | — | — | 0 |

## Lisensi

Kode proyek ini menggunakan [MIT License](LICENSE). Lisensi ini tidak memberikan hak atas konten pihak ketiga, termasuk foto, video, merek, dan konten dari platform sumber.

---
Sumber: endpoint publik `api.idn.app/graphql` dan `showroom-live.com/api`. Proyek fans, tidak berafiliasi dengan JKT48, IDN, atau SHOWROOM.
