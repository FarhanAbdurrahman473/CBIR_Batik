# CBIR Batik Indonesia

Sistem **Content-Based Image Retrieval (CBIR)** untuk menemukan gambar batik yang mirip berdasarkan fitur visual. Proyek ini membandingkan histogram warna **HSV**, tekstur **Local Binary Patterns (LBP)**, dan fusi keduanya menggunakan **Cosine Similarity**.

## Ringkasan

- Dataset: [`muhammadsalmanalfaridzi/Batik-Indonesia`](https://huggingface.co/datasets/muhammadsalmanalfaridzi/Batik-Indonesia)
- Hasil audit dataset: **2.599 gambar**, **38 kelas**, sekitar **422 MB**
- Pembagian data: **1.990 gallery** dan **510 query** (80/20 per kelas, `random_state=42`)
- Duplikat identik/near-duplicate dikelompokkan agar tidak terpisah antara query dan gallery
- Evaluasi: **Precision@5**, **Recall@5**, **Precision@10**, **Recall@10**, dan **mAP**
- Uji ketahanan: augmentasi query serta preprocessing + augmentasi query

## Hasil Baseline

| Model | mAP | P@5 | R@5 | P@10 | R@10 |
|---|---:|---:|---:|---:|---:|
| HSV | 0.0829 | 0.2592 | 0.0181 | 0.1953 | 0.0261 |
| LBP | 0.0854 | 0.2255 | 0.0160 | 0.1869 | 0.0261 |
| HSV-LBP | **0.0901** | **0.2800** | **0.0198** | **0.2082** | **0.0282** |

Baseline acak memperoleh mAP sekitar **0.040**. Model terbaik dipilih berdasarkan mAP, bukan berdasarkan skor cosine satu gambar.

Pada skenario robustness, HSV-LBP memperoleh mAP tertinggi, yaitu **0.0905** untuk preprocessing + augmentasi query.

## Struktur Proyek

```text
New_image_retrieval/
├── CBIR_Batik.ipynb                  # Notebook utama (lokal)
├── requirements.txt
├── README.md
├── dataset/                          # Dataset hasil unduhan (di-ignore)
├── metadata/                         # Inventaris, duplikat, split (di-ignore)
├── features/                         # Fitur HSV/LBP/fusi (di-ignore)
├── results/                          # Ranking, metrik, figur (di-ignore)
└── reports/                          # Laporan akhir (di-ignore)
```

## Instalasi

Disarankan menggunakan Python 3.12 dan virtual environment.

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

## Menjalankan

1. Buka `CBIR_Batik.ipynb` menggunakan kernel dari `.venv`.
2. Jalankan sel secara berurutan dari atas ke bawah.
3. Dataset akan diunduh otomatis ke `dataset/Batik-Indonesia`.
4. Artefak akan dibuat di `metadata/`, `features/`, `results/`, dan `reports/`.



## Alur Pipeline

1. Unduh dan audit dataset.
2. Deteksi duplikat dan bagi data menjadi query/gallery.
3. Preprocessing 256x256 dengan padding dan mask.
4. Ekstraksi fitur HSV, LBP, dan fusi HSV-LBP.
5. Retrieval dengan Cosine Similarity dan perhitungan metrik.
6. Eksperimen robustness melalui augmentasi query.
7. Pembuatan tabel perbandingan dan laporan akhir.

## Catatan Metodologis

- Proyek ini **bukan pelatihan CNN atau model deep learning**. Istilah "pelatihan" berarti membangun indeks fitur dari data gallery.
- Query itu sendiri dan seluruh anggota grup duplikatnya dikeluarkan dari kandidat gallery saat evaluasi.
- Fusi HSV-LBP tidak diasumsikan selalu lebih baik; kesimpulan diambil dari metrik yang terukur.
- Baseline acak hanya menjadi pembanding dan tidak dipakai untuk memilih model terbaik.

## Dataset dan Lisensi

Dataset bersumber dari Hugging Face dan mencantumkan lisensi **Apache-2.0** pada halaman dataset. Baca dataset card dan ketentuan lisensi sebelum mendistribusikan atau menggunakan data untuk keperluan komersial.
