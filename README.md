# SBCA-Project

**Strategi Brand Communication Sentimen Analisis (SBCA)**

Kumpulan data mentah hasil scraping TikTok untuk analisis sentimen dan strategi komunikasi empat brand: Kopi Kenangan, Roti O, Wardah, dan EksportBag.

## Struktur folder

```
SBCA-Project/
├── README.md
└── data/
    ├── Kopi-Kenangan/
    ├── Roti-O/
    ├── Wardah/
    └── EksportBag/
```

## Sumber dataset

Semua file dihasilkan oleh Actor **TikTok Scraper** di [Apify](https://apify.com) dan diekspor dalam format JSON. Isinya adalah data asli dan tidak diubah, dikurangi, atau disaring sama sekali. Kolom `input` di setiap baris menunjukkan kata kunci pencarian yang dipakai saat scraping.

| Brand | File | Jumlah baris | Ukuran | SHA-256 (12 awal) | Kata kunci pencarian (jumlah baris) |
|---|---|---|---|---|---|
| EksportBag | `dataset_tiktok-scraper_2026-12-25_06-21-12-500.json` | 200 | 973 KB | `65080385bddf` | "Tas" (100), "ExsportBag" (100) |
| Kopi-Kenangan | `dataset_tiktok-scraper_2026-12-19_08-02-52-049.json` | 201 | 1021 KB | `cce5c9882c06` | "Kopi Kenangan indonesia" (100), "Coffe" (100), "Kopi kenangan indonesia" (1) |
| Roti-O | `dataset_tiktok-scraper_2026-12-19_08-35-46-662.json` | 102 | 544 KB | `dfa91c90aded` | "Roti dan Coffe" (1), "Roti O" (100), "Kopi kenangan indonesia" (1) |
| Wardah | `dataset_tiktok-scraper_2026-12-25_06-18-43-619.json` | 200 | 1079 KB | `a72ace0bb75d` | "Wardah Indonesia" (100), "MakeUp" (100) |

## Catatan penggunaan

- Satu file bisa berisi baris dari kata kunci umum (misalnya "Coffe", "MakeUp", "Tas") selain kata kunci brand. Baris tersebut sengaja dibiarkan agar data asli tetap utuh; saring lewat kolom `input` atau teks konten bila perlu.
- Tanggal ekspor ada di nama file (format `tahun-bulan-tanggal_jam-menit-detik`).
- Untuk memastikan file tidak berubah, bandingkan SHA-256 file dengan tabel di atas.
