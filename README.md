# Agung Sutra Satria-2506564014 UAS ADKP 🔥 Prediksi Risiko Penyalaan pada Kecelakaan Pipa Cairan Berbahaya

Tugas Pengganti UAS (individu): Pemodelan Berbasis Python · Domain *Process Safety*

**Nama:** Agung Sutra Satria · **NPM:** 2506564014 · **Mata kuliah:** ADKP

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/USERNAME/pipeline-ignition-risk/blob/main/Prediksi_Risiko_Penyalaan_Pipa.ipynb)

## 1. Latar belakang dan tujuan
Penyalaan setelah pelepasan cairan berbahaya dapat berkembang menjadi kebakaran atau ledakan. Proyek ini menguji apakah informasi tentang lokasi, jenis cairan, dan penyebab dapat dipakai untuk menapis skenario pelepasan yang berisiko menyala.

## Kebaruan (kontribusi proyek)
Klaim ini terbatas pada proyek ini. Belum dilakukan tinjauan pustaka sistematis, sehingga tidak diklaim sebagai yang pertama.

1. **Uji bias pelaporan.** Model diuji ulang setelah kejadian di bawah ambang lapor 5 galon dikeluarkan, untuk memeriksa seberapa besar kinerja bergantung pada cara data dikumpulkan.
2. **Pemilihan fitur sadar kebocoran informasi.** Variabel akibat kejadian (korban, biaya, ledakan, evakuasi) dikeluarkan.
3. **Evaluasi untuk kejadian langka.** PR-AUC dengan interval bootstrap, uji lintas waktu, dan pertukaran recall terhadap alarm palsu.
4. **Jembatan ke analisis keselamatan proses.** Event tree, matriks risiko, dan zona ledakan disusun dengan data kecelakaan yang sama; volume skenario ledakan diambil dari data tersebut.

## 2. Data
PHMSA *Oil Pipeline Accidents, 2010–Present* (Kaggle): 2.795 baris, 48 kolom; 95 kejadian penyalaan (3,4%). Data tahun 2017 hanya 2 baris. Setelah satu penyaringan, dipakai 2.791 baris.

## 3. Metode
1. Mengeluarkan kasus dengan kebakaran sebagai penyebab primer.
2. Membuang kolom yang baru diketahui setelah kejadian.
3. Pembagian *stratified* 75/25.
4. *One-hot encoding*, imputasi, dan standardisasi dalam `Pipeline`.
5. Membandingkan Logistic Regression, Random Forest, dan Gradient Boosting dengan *repeated stratified 5-fold CV*.
6. *Grid search* dengan PR-AUC, lalu pemilihan ambang dari data latih.

## 4. Hasil (data uji)

| Ukuran | Nilai | Interval bootstrap 95% |
|---|---|---|
| PR-AUC (acak sekitar 0,034) | 0,264 | 0,111 – 0,446 |
| ROC-AUC | 0,801 | 0,694 – 0,892 |

| Pilihan ambang | Recall uji | Precision uji | Alarm palsu |
|---|---|---|---|
| F2 maksimum | 0,29 | 0,23 | 24 |
| Target recall 70% (latih) | 0,79 | 0,11 | 156 |

Uji lintas waktu (latih 2010–2014, uji 2015–2017): PR-AUC 0,331, ROC-AUC 0,767.

![Evaluasi](images/evaluasi.png)
![Pola penyalaan](images/pola_penyalaan.png)
![Faktor berpengaruh](images/faktor.png)

## 5. Temuan penting: bias pelaporan
Pada data latih, 27% kejadian bervolume ≤ 0,12 barel berujung penyalaan, dibanding sekitar 1% pada 0,12–100 barel. Kebakaran wajib dilaporkan, sedangkan pelepasan di bawah 5 galon tanpa konsekuensi lain umumnya tidak.

Hasil CV pada data latih (model dan hyperparameter sama):

| Data | Fitur volume | Penyalaan | PR-AUC (acuan acak) | ROC-AUC |
|---|---|---|---|---|
| Semua kejadian | tidak | 70 | 0,358 (0,033) | 0,830 |
| Semua kejadian | ya | 70 | 0,538 (0,033) | 0,901 |
| Hanya ≥ 5 galon | tidak | 32 | 0,067 (0,016) | 0,700 |
| Hanya ≥ 5 galon | ya | 32 | 0,145 (0,016) | 0,751 |

**Artinya:** membuang kolom volume belum menghilangkan bias. Kinerja model utama sangat bergantung pada kejadian di bawah 5 galon. Pada kejadian di atas ambang itu, kemampuannya jauh lebih lemah. Hasil ini konsisten dengan bias pelaporan, tetapi belum membuktikannya, karena kejadian kecil yang menyala bisa juga berbeda secara fisik. Jumlah penyalaan yang tersisa pun sedikit.

## Visualisasi risiko dan simulasi
![Event tree](images/event_tree.png)
![Matriks risiko](images/matriks_risiko.png)
![Peta](images/peta.png)
![Monte Carlo](images/monte_carlo.png)

## Pemodelan zona ledakan (area paling bahaya sampai risiko lebih rendah)
Model *first principle* dan empiris, terpisah dari model machine learning. Skenario: ledakan awan uap HVL yang didekati sebagai propana.

- Setara TNT: W = 0,10 × m × Hc / H_TNT, dengan Hc = 46.333 dan H_TNT = 4.680 kJ/kg [6].
- Tekanan lebih: persamaan Kinney–Graham [8], dengan Z = R / (2W)^(1/3).
- Batas zona: 1, 3, 5, dan 10 psi [7].
- Asumsi: massa jenis 493 kg/m³, seluruh pelepasan masuk awan uap, faktor pantulan tanah 2.

| Skenario (volume LPG/NGL dari data) | ≥ 10 psi | 5 psi | 3 psi | 1 psi | Rumus EPA (1 psi) |
|---|---|---|---|---|---|
| Median, 4 barel | 28 m | 39 m | 52 m | 115 m | 115 m |
| Persentil 90, 1.075 barel | 179 m | 252 m | 336 m | 740 m | 743 m |
| Maksimum, 23.702 barel | 502 m | 706 m | 942 m | 2.076 m | 2.083 m |

Angka pada kolom zona adalah jarak terluar dari sumber. Kecocokan dengan EPA merupakan pemeriksaan konsistensi, bukan validasi lapangan, dan bergantung pada faktor pantulan yang dipilih.

![Zona ledakan](images/zona_ledakan.png)
![Tekanan dan jarak](images/tekanan_jarak.png)

**Tidak untuk menetapkan jarak aman nyata.** Area di luar 1 psi bukan jaminan aman. Radiasi panas, serpihan, angin, dan kepadatan peralatan tidak dihitung.

## 6. Keterbatasan
- Kinerja model masih rendah dan **tidak untuk keputusan keselamatan nyata**.
- Hanya 94 kejadian penyalaan.
- Beberapa koordinat salah catat dan belum diperbaiki pada fitur model.
- Kategori penyebab ditetapkan setelah kejadian.
- Tidak ada data sumber penyalaan, cuaca, atau tekanan operasi.

## 7. Cara menjalankan
- **Colab:** klik tombol di atas, lalu **Runtime → Run all**.
- **Lokal:** `pip install -r requirements.txt jupyter`, lalu buka notebook.

## 8. Struktur repositori
```
├── data/database.csv
├── images/
├── Prediksi_Risiko_Penyalaan_Pipa.ipynb
├── requirements.txt
└── README.md
```

## 9. Referensi
1. U.S. Department of Transportation, PHMSA. *Oil Pipeline Accidents, 2010–Present*. https://www.kaggle.com/datasets/usdot/pipeline-accidents
2. 49 CFR Part 195, Subpart B (termasuk §195.50). https://www.ecfr.gov/current/title-49/subtitle-B/chapter-I/subchapter-D/part-195/subpart-B
3. PHMSA. *Pipeline Incident Report Criteria History*. https://www.phmsa.dot.gov/sites/phmsa.dot.gov/files/2025-07/PHMSA%20Incident%20Report%20Criteria%20Change%20History%202021-01-11_1.pdf
4. Saito, T. & Rehmsmeier, M. (2015). The precision-recall plot is more informative than the ROC plot when evaluating binary classifiers on imbalanced datasets. *PLOS ONE*, 10(3), e0118432. [Unduh PDF](https://journals.plos.org/plosone/article/file?id=10.1371/journal.pone.0118432&type=printable)
5. Dokumentasi scikit-learn. https://scikit-learn.org/stable/
6. US EPA. *Risk Management Program Guidance for Offsite Consequence Analysis*, Appendices (Persamaan C-1, Exhibit C-1). [Unduh PDF](https://www.epa.gov/sites/default/files/2017-05/documents/oca-apds.pdf)
7. Zipf, R.K. & Cashdollar, K.L. *Explosions and Refuge Chambers*. NIOSH. [Unduh PDF](https://www.cdc.gov/niosh/docket/archive/pdfs/NIOSH-125/125-ExplosionsandRefugeChambers.pdf)
8. Kinney, G.F. & Graham, K.J. (1985). *Explosive Shocks in Air*, 2nd ed. Springer. Persamaan dikutip melalui *A Comparison of Fireball Luminous Efficiency Models using Acoustic Records*, arXiv:2408.04078. [Unduh PDF](https://arxiv.org/pdf/2408.04078)
