# jkt48-recent

[AUTO] Riwayat live member JKT48 di **IDN Live** dan **SHOWROOM**, dipantau oleh program di GitHub Actions dengan jeda 30 detik setelah tiap siklus polling.
Data publik, bebas dipakai. Terakhir diperbarui: 29 Des 2026, 17.05 WIB.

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
| Maxine | IDN Live | hai | 29 Des 2026, 15.35 | 22.556 |
| Marsha | IDN Live | Haiiiuuu | 29 Des 2026, 16.03 | 38.091 |
| Christy | IDN Live | Wedeh | 29 Des 2026, 16.04 | 38.165 |
| Kathrina | IDN Live | temenin pergi | 29 Des 2026, 16.05 | 20.673 |
| Nayla | SHOWROOM |  | 29 Des 2026, 16.38 | 2.151 |
| Jazzy | IDN Live | ini jeji | 29 Des 2026, 16.48 | 3.285 |
| Oniel | IDN Live | 🙌🏻 | 29 Des 2026, 16.59 | 1.625 |

## Live terakhir — Des 2026

| Member | Platform | Caption | Mulai (WIB) | Durasi | Penonton puncak | Gift | Gold / Poin | Star | Komentar |
|---|---|---|---|---|---|---|---|---|---|
| Oniel | IDN Live | 🙌🏻 | 29 Des 2026, 16.56 | 0m | 0 | 0 | — | — | 0 |
| Lulu | IDN Live | hi | 29 Des 2026, 13.34 | 6m | 717 | 0 | — | — | 0 |
| Bella | IDN Live | Hellooo | 29 Des 2026, 12.44 | 56m | 5.619 | 0 | — | — | 0 |
| Marsha | IDN Live | Ayo ngobrol bareng! | 29 Des 2026, 11.02 | 42m | 23.473 | 0 | — | — | 0 |
| Marsha | IDN Live | Ayo ngobrol bareng! | 29 Des 2026, 10.57 | 3m | 2.647 | 0 | — | — | 0 |
| Christy | IDN Live | Wedeh | 29 Des 2026, 10.56 | 44m | 29.438 | 0 | — | — | 0 |
| Kathrina | IDN Live | temenin pergi | 29 Des 2026, 10.56 | 43m | 27.617 | 0 | — | — | 0 |
| Marsha | IDN Live | Ayo ngobrol bareng! | 29 Des 2026, 10.52 | 3m | 2.217 | 0 | — | — | 0 |
| Oniel | IDN Live | 🙌🏻 | 29 Des 2026, 00.11 | 32m | 4.045 | 0 | — | — | 0 |
| Trisha | IDN Live | haai | 28 Des 2026, 23.29 | 98m | 13.775 | 0 | — | — | 0 |
| Mikaela | IDN Live | Ayo ngobrol bareng! | 28 Des 2026, 23.05 | 55m | 6.151 | 0 | — | — | 0 |
| Lulu | IDN Live | hi | 28 Des 2026, 22.19 | 92m | 9.611 | 0 | — | — | 0 |
| JKT48 | IDN Live | Pertaruhan Cinta - 2026/12/28 | 28 Des 2026, 18.44 | 120m | 2.281 | 0 | — | — | 0 |
| Gita | IDN Live | Gits | 28 Des 2026, 17.58 | 62m | 10.682 | 0 | — | — | 0 |
| Oniel | IDN Live | 🙌🏻 | 28 Des 2026, 17.58 | 62m | 12.027 | 0 | — | — | 0 |
| Indah | IDN Live | Ayo ngobrol bareng! | 28 Des 2026, 16.51 | 14m | 2.519 | 0 | — | — | 0 |
| Indah | IDN Live | Ayo ngobrol bareng! | 28 Des 2026, 15.18 | 77m | 13.929 | 0 | — | — | 0 |
| Michie | IDN Live | hai guys | 28 Des 2026, 15.18 | 59m | 14.898 | 0 | — | — | 0 |
| Elin | IDN Live | Hai | 28 Des 2026, 15.04 | 34m | 3.612 | 0 | — | — | 0 |
| Trisha | IDN Live | haaii | 27 Des 2026, 23.16 | 92m | 13.387 | 0 | — | — | 0 |
| Oniel | IDN Live | 🙌🏻 | 27 Des 2026, 23.08 | 64m | 6.684 | 0 | — | — | 0 |
| Nala | IDN Live | bismillah  | 27 Des 2026, 23.01 | 75m | 17.299 | 0 | — | — | 0 |
| Nachia | IDN Live | Ayo ngobrol bareng! | 27 Des 2026, 22.58 | 78m | 16.451 | 0 | — | — | 0 |
| Nala | IDN Live | oy | 27 Des 2026, 22.58 | 2m | 689 | 0 | — | — | 0 |
| Maxine | IDN Live | malaaaam  | 27 Des 2026, 22.30 | 65m | 5.132 | 0 | — | — | 0 |
| Levi | IDN Live | hai | 27 Des 2026, 22.28 | 92m | 9.661 | 0 | — | — | 0 |
| Ekin | IDN Live | hai hai | 27 Des 2026, 22.25 | 123m | 18.357 | 0 | — | — | 0 |
| Cynthia | IDN Live | Ayo ngobrol bareng! | 27 Des 2026, 22.21 | 101m | 10.793 | 0 | — | — | 0 |
| Giaa | IDN Live | p | 27 Des 2026, 22.12 | 96m | 6.292 | 0 | — | — | 0 |
| Jazzy | IDN Live | ini jeji | 27 Des 2026, 21.58 | 67m | 5.184 | 0 | — | — | 0 |
| Heidi | IDN Live | hi | 27 Des 2026, 21.47 | 76m | 5.400 | 0 | — | — | 0 |
| Maira | IDN Live | Ayo ngobrol bareng! | 27 Des 2026, 21.42 | 92m | 7.356 | 0 | — | — | 0 |
| Intan | IDN Live | mkn | 27 Des 2026, 21.42 | 94m | 14.250 | 0 | — | — | 0 |
| Heidi | IDN Live | hi | 27 Des 2026, 21.41 | 5m | 643 | 0 | — | — | 0 |
| Virgi | IDN Live | iya | 27 Des 2026, 21.41 | 92m | 11.023 | 0 | — | — | 0 |
| Carissa | IDN Live | Helloooo 🫰🏻 | 27 Des 2026, 21.30 | 97m | 8.854 | 0 | — | — | 0 |
| Ribka | IDN Live | P | 27 Des 2026, 21.23 | 102m | 14.065 | 0 | — | — | 0 |
| Gracie | IDN Live | Ayo ngobrol bareng! | 27 Des 2026, 21.22 | 101m | 13.867 | 0 | — | — | 0 |
| Rara | IDN Live | Halllooo | 27 Des 2026, 21.10 | 73m | 6.492 | 0 | — | — | 0 |
| Lulu | IDN Live | hii | 27 Des 2026, 21.07 | 92m | 10.391 | 0 | — | — | 0 |

## Lisensi

Kode proyek ini menggunakan [MIT License](LICENSE). Lisensi ini tidak memberikan hak atas konten pihak ketiga, termasuk foto, video, merek, dan konten dari platform sumber.

---
Sumber: endpoint publik `api.idn.app/graphql` dan `showroom-live.com/api`. Proyek fans, tidak berafiliasi dengan JKT48, IDN, atau SHOWROOM.
