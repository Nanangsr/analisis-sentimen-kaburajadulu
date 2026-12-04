# Analisis Sentimen #KaburAjaDulu di X

1.595 tweet berbahasa Indonesia bertagar #KaburAjaDulu (1 Januari – 21 Februari 2025).

## ⚠️ Status: hasil sentimen belum valid
Audit 4 Des 2026 menemukan dua masalah di `analisis_sentimen_kaburajadulu.ipynb`:
1. Model `indobenchmark/indobert-base-p1` dipakai **tanpa fine-tuning**. Lapisan klasifikasinya masih acak (notebook sendiri menampilkan peringatan "newly initialized… You should probably TRAIN this model"), sehingga label negatif/netral/positif belum bermakna.
2. Stemmer bahasa Inggris (`PorterStemmer`) dipakai untuk teks bahasa Indonesia.

Rencana perbaikan: model sentimen Indonesia yang sudah di-fine-tune, 200 tweet dilabel manual sebagai validasi (F1 dan Cohen's kappa), stemmer Sastrawi, dan analisis topik.

## Data dan privasi
`kaburajadulu_tweets.csv` sudah dibersihkan dari username, ID pengguna, URL tweet, lokasi, dan URL gambar. Teks tweet tetap milik penulisnya; jangan tampilkan tweet individual bersama identitas penulis.
