# Klasifikasi Biaya Makan Sehat

Proyek **Machine Learning** untuk mengklasifikasikan biaya makan sehat menggunakan data dari FAOSTAT.

## Dataset
Data diambil dari **FAOSTAT (FAO)**, domain CAHD:
https://www.fao.org/faostat/en/#data/CAHD
Unduh datanya langsung dari situs tersebut dan ikuti ketentuan lisensinya.

## Metode
- Bahasa dan library: Python, Pandas, scikit-learn
- Target: tingkat biaya makan sehat (Rendah, Sedang, Tinggi)
- Model yang dibandingkan: SVM, k-NN, Random Forest, Naive Bayes, dan Decision Tree
- Evaluasi: accuracy dan F1-score macro

## Hasil
Dari percobaan membandingkan 5 model untuk memprediksi tingkat biaya makan sehat (Rendah, Sedang, Tinggi), SVM memberi hasil paling baik dengan accuracy 61,11% dan F1-Score macro 59,39%. Random Forest dan Naive Bayes ada di urutan berikutnya dengan accuracy yang sama, 56,30%, disusul k-NN (55,19%). Decision Tree paling rendah dengan accuracy 52,22%.

## Cara menjalankan
Buka notebook `klasifikasi_biaya_makan_sehat_faostat.ipynb` di Google Colab, unduh data dari link di atas, lalu jalankan sel dari atas ke bawah.
