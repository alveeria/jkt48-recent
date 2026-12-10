# jkt48-recent

[AUTO] Riwayat live member JKT48 di **IDN Live** dan **SHOWROOM**, dipantau oleh program di GitHub Actions dengan jeda 30 detik setelah tiap siklus polling.
Data publik, bebas dipakai. Terakhir diperbarui: 10 Des 2026, 19.06 WIB.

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
| Elin | IDN Live | Hai | 10 Des 2026, 18.05 | 2.540 |
| Trisha | IDN Live | haai | 10 Des 2026, 18.37 | 3.686 |
| Nayla | IDN Live | ないら | 10 Des 2026, 18.37 | 2.062 |
| JKT48 | IDN Live | Sambil Menggandeng Erat Tanganku - 2026/12/10 | 10 Des 2026, 18.45 | 208 |
| Fritzy | IDN Live | lalala hi | 10 Des 2026, 18.51 | 1.393 |
| Indah | IDN Live | Ayo ngobrol bareng! | 10 Des 2026, 19.02 | 430 |
| Gita | IDN Live | Gits | 10 Des 2026, 19.01 | 287 |
| Oniel | IDN Live | sebelum vc😚 | 10 Des 2026, 19.01 | 424 |

## Live terakhir — Des 2026

| Member | Platform | Caption | Mulai (WIB) | Durasi | Penonton puncak | Gift | Gold / Poin | Star | Komentar |
|---|---|---|---|---|---|---|---|---|---|
| Giaa | IDN Live | p | 10 Des 2026, 16.12 | 66m | 2.592 | 0 | — | — | 0 |
| Lia | IDN Live | Ayo ngobrol bareng! | 10 Des 2026, 16.07 | 62m | 2.617 | 0 | — | — | 0 |
| Fahira | IDN Live | ada apa??? | 10 Des 2026, 15.47 | 49m | 3.083 | 0 | — | — | 0 |
| Maira | IDN Live | Ayo ngobrol bareng! | 10 Des 2026, 15.40 | 68m | 3.472 | 0 | — | — | 0 |
| Rara | IDN Live | Hiii | 9 Des 2026, 17.44 | 31m | 1.167 | 0 | — | — | 0 |
| Fahira | IDN Live | ada apa??? | 9 Des 2026, 17.40 | 35m | 1.608 | 0 | — | — | 0 |
| Cynthia | IDN Live | Ayo ngobrol bareng! | 9 Des 2026, 17.33 | 42m | 2.819 | 0 | — | — | 0 |
| Daisy | IDN Live | Hellowww | 9 Des 2026, 17.22 | 53m | 2.004 | 0 | — | — | 0 |
| Jazzy | IDN Live | jeji pokonya | 9 Des 2026, 17.11 | 64m | 2.949 | 0 | — | — | 0 |
| Carissa | IDN Live | Mau makannn  | 9 Des 2026, 17.10 | 65m | 3.428 | 0 | — | — | 0 |
| Lily | IDN Live | Hi    | 9 Des 2026, 16.51 | 53m | 6.522 | 0 | — | — | 0 |
| Elin | IDN Live | Hai | 9 Des 2026, 16.46 | 77m | 3.775 | 0 | — | — | 0 |
| Erine | IDN Live | hai | 9 Des 2026, 16.28 | 0m | 41 | 0 | — | — | 0 |
| Erine | IDN Live | hai | 9 Des 2026, 16.26 | 1m | 414 | 0 | — | — | 0 |
| Fritzy | IDN Live | ehheheh | 9 Des 2026, 16.15 | 64m | 5.739 | 0 | — | — | 0 |
| Muthe | IDN Live | Hi | 9 Des 2026, 15.58 | 65m | 4.654 | 0 | — | — | 0 |
| Lana | IDN Live | Haii | 9 Des 2026, 15.29 | 60m | 7.943 | 0 | — | — | 0 |
| Aralie | IDN Live | absen dulu  | 9 Des 2026, 15.23 | 63m | 12.140 | 0 | — | — | 0 |
| Erine | IDN Live | hai | 9 Des 2026, 15.23 | 63m | 12.256 | 0 | — | — | 0 |
| Gita | IDN Live | Gits | 9 Des 2026, 15.16 | 62m | 6.561 | 0 | — | — | 0 |
| Bella | IDN Live | Hellooo | 9 Des 2026, 14.45 | 64m | 5.059 | 0 | — | — | 0 |
| Rilly | IDN Live | SMA CITOOO | 9 Des 2026, 14.33 | 65m | 4.122 | 0 | — | — | 0 |
| Mikaela | IDN Live | Ayo ngobrol bareng! | 9 Des 2026, 14.33 | 70m | 5.624 | 0 | — | — | 0 |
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

## Lisensi

Kode proyek ini menggunakan [MIT License](LICENSE). Lisensi ini tidak memberikan hak atas konten pihak ketiga, termasuk foto, video, merek, dan konten dari platform sumber.

---
Sumber: endpoint publik `api.idn.app/graphql` dan `showroom-live.com/api`. Proyek fans, tidak berafiliasi dengan JKT48, IDN, atau SHOWROOM.
