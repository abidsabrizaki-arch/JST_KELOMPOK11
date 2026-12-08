Analisis Perbandingan Klasifikasi Penyakit Daun Bacterial Spot pada Paprika Menggunakan Algoritma Backpropagation dan Convolutional Neural Network (CNN)

Repositori ini berisi dataset dan notebook penelitian yang membandingkan kinerja tiga konfigurasi jaringan saraf tiruan dalam mengklasifikasikan citra daun paprika ke dalam dua kategori, yaitu Bacterial Spot dan Healthy. Penelitian menggunakan dataset PlantVillage dengan membandingkan model Jaringan Saraf Tiruan (JST) Dense sebagai baseline, JST Dense dengan Class Weight, serta Convolutional Neural Network (CNN) dengan Class Weight. Seluruh model dilatih menggunakan algoritma Backpropagation untuk mengetahui konfigurasi yang menghasilkan kinerja klasifikasi terbaik.

Dataset

Dataset yang digunakan adalah PlantVillage Dataset, yang diperoleh melalui repositori GitHub PlantVillage yang dikelola oleh techannu.

Sumber dataset: https://github.com/techannu/PlantVillage

Dataset yang digunakan terdiri atas 2.473 citra daun paprika dengan dua kelas klasifikasi:

Label	Kelas	Jumlah Citra
0	Bacterial Spot	997
1	Healthy	1.476
Total		2.473

Kelas Bacterial Spot menunjukkan citra daun paprika yang terinfeksi penyakit bercak bakteri, sedangkan kelas Healthy menunjukkan citra daun paprika dalam kondisi sehat.

Konfigurasi Eksperimen

Penelitian membandingkan tiga konfigurasi model dengan pembagian dataset yang sama. Seluruh model menggunakan algoritma pembelajaran Backpropagation, optimizer Adam, dan fungsi loss Binary Cross-Entropy.

1. Jaringan Saraf Tiruan Dense (Baseline)

Eksperimen pertama menggunakan arsitektur JST Dense tanpa penerapan Class Weight.

Arsitektur model:

Input: citra berukuran 128 × 128 × 3.
Flatten untuk mengubah citra menjadi vektor satu dimensi.
Dense layer dengan 64 neuron dan aktivasi ReLU.
Dropout sebesar 0,3.
Dense layer dengan 32 neuron dan aktivasi ReLU.
Output layer dengan 1 neuron dan aktivasi Sigmoid.

Model ini digunakan sebagai baseline untuk mengetahui kinerja awal klasifikasi citra daun paprika menggunakan jaringan saraf tiruan Dense.

Hasil pengujian:

Akurasi testing: 61,19%
Prediksi benar: 227 dari 371 citra.
Prediksi kelas Bacterial Spot yang benar: 6 citra.
Prediksi kelas Healthy yang benar: 221 citra.
2. Jaringan Saraf Tiruan Dense dengan Class Weight

Eksperimen kedua menggunakan arsitektur Dense yang sama dengan eksperimen pertama, tetapi menerapkan Class Weight dalam proses pelatihan.

Class Weight digunakan untuk memberikan bobot berbeda terhadap kesalahan klasifikasi berdasarkan distribusi jumlah data setiap kelas.

Bobot kelas yang digunakan:

Bacterial Spot: 1,23997
Healthy: 0,83785

Hasil pengujian:

Akurasi testing: 59,57%.
Seluruh 371 citra diprediksi sebagai kelas Healthy.
Tidak terdapat citra Bacterial Spot yang berhasil diklasifikasikan dengan benar.

Hasil ini menunjukkan bahwa penerapan Class Weight pada konfigurasi Dense yang digunakan belum mampu meningkatkan kemampuan model dalam mengenali kedua kelas.

3. Convolutional Neural Network (CNN) dengan Class Weight

Eksperimen ketiga menggunakan arsitektur CNN dengan tiga blok konvolusi dan pooling untuk mengekstraksi karakteristik visual citra daun paprika.

Arsitektur model:

Conv2D dengan 32 filter, kernel 3 × 3, aktivasi ReLU, dan padding same.
MaxPooling2D dengan ukuran 2 × 2.
Conv2D dengan 64 filter, kernel 3 × 3, dan aktivasi ReLU.
MaxPooling2D dengan ukuran 2 × 2.
Conv2D dengan 128 filter, kernel 3 × 3, dan aktivasi ReLU.
MaxPooling2D dengan ukuran 2 × 2.
GlobalAveragePooling2D.
Dense dengan 64 neuron dan aktivasi ReLU.
Dropout sebesar 0,4.
Output layer dengan 1 neuron dan aktivasi Sigmoid.

Model CNN juga menerapkan Class Weight untuk membantu menangani perbedaan distribusi jumlah citra pada masing-masing kelas.

Hasil pengujian:

Akurasi testing: 98,65%.
Prediksi benar: 366 dari 371 citra.
F1-Score Bacterial Spot: 0,9832.
F1-Score Healthy: 0,9888.
Konfigurasi Pelatihan

Seluruh eksperimen menggunakan konfigurasi pelatihan berikut:

Parameter	Nilai
Optimizer	Adam
Loss Function	Binary Cross-Entropy
Maximum Epoch	15
Batch Size	16
Early Stopping	Ya
Monitor	Validation Loss
Patience	4
Restore Best Weights	True
Input Image	128 × 128 × 3
Output Activation	Sigmoid

Early Stopping digunakan untuk memantau validation loss selama proses pelatihan. Dengan restore_best_weights=True, bobot model dikembalikan ke kondisi dengan validation loss terbaik.

Pada eksperimen CNN, nilai validation loss terendah sebesar 0,0580 diperoleh pada epoch ke-14. Oleh karena itu, bobot pada epoch tersebut digunakan untuk evaluasi data testing.

Evaluasi Model

Evaluasi dilakukan menggunakan data testing sebanyak 371 citra yang telah dipisahkan sejak awal. Ketiga eksperimen menggunakan subset pengujian yang sama agar hasil klasifikasi dapat dibandingkan secara langsung.

Metrik evaluasi yang digunakan meliputi:

Accuracy: mengukur persentase keseluruhan prediksi yang benar.
Precision: mengukur ketepatan prediksi pada masing-masing kelas.
Recall: mengukur kemampuan model mengenali data aktual pada masing-masing kelas.
F1-Score: mengukur keseimbangan antara precision dan recall.
Confusion Matrix: menunjukkan jumlah prediksi benar dan salah pada setiap kelas.
Ringkasan Hasil

Hasil perbandingan ketiga eksperimen berdasarkan akurasi pengujian:

Komponen	JST Dense	JST Dense + Class Weight	CNN + Class Weight
Arsitektur	Dense	Dense	CNN
Class Weight	Tidak	Ya	Ya
Akurasi Validasi Terbaik	62,26%	60,11%	98,38%
Akurasi Testing	61,19%	59,57%	98,65%

Berdasarkan hasil pengujian, CNN dengan Class Weight menghasilkan akurasi tertinggi dibandingkan kedua konfigurasi Dense.

Classification Report CNN

Hasil evaluasi model CNN dengan Class Weight berdasarkan masing-masing kelas:

Kelas	Precision	Recall	F1-Score
Bacterial Spot	0,9932	0,9733	0,9832
Healthy	0,9821	0,9955	0,9888
Macro Average	0,9877	0,9844	0,9860
Weighted Average	0,9866	0,9865	0,9865
Confusion Matrix

Confusion Matrix dari ketiga eksperimen:

1. JST Dense (Baseline)

Aktual / Prediksi	Bacterial Spot	Healthy
Bacterial Spot	6	144
Healthy	0	221

Total prediksi benar: 227 dari 371 citra.

2. JST Dense dengan Class Weight

Aktual / Prediksi	Bacterial Spot	Healthy
Bacterial Spot	0	150
Healthy	0	221

Total prediksi benar: 221 dari 371 citra.

3. CNN dengan Class Weight

Aktual / Prediksi	Bacterial Spot	Healthy
Bacterial Spot	146	4
Healthy	1	220

Total prediksi benar: 366 dari 371 citra.

Hasil Pelatihan CNN

Pada eksperimen CNN dengan Class Weight, diperoleh hasil pelatihan sebagai berikut:

Training Accuracy pada epoch ke-15: 96,48%.
Validation Accuracy tertinggi: 98,38% pada epoch ke-11.
Training Loss pada epoch ke-15: 0,1082.
Validation Loss terendah: 0,0580 pada epoch ke-14.

Model mencapai batas maksimum 15 epoch tanpa dihentikan lebih awal oleh Early Stopping. Namun, bobot model dikembalikan ke epoch ke-14 berdasarkan nilai validation loss terbaik.

Pembahasan Hasil

Berdasarkan hasil penelitian, model CNN dengan Class Weight memberikan kinerja terbaik dalam mengklasifikasikan citra daun paprika ke dalam kelas Bacterial Spot dan Healthy.

CNN memiliki kemampuan mengekstraksi fitur spasial secara otomatis melalui lapisan konvolusi dan pooling. Hal tersebut memungkinkan model mempelajari karakteristik visual seperti warna, tekstur, bentuk, serta pola bercak pada permukaan daun.

Berbeda dengan CNN, model Dense memproses citra yang telah diubah menjadi vektor satu dimensi sehingga karakteristik spasial citra tidak dipelajari secara langsung melalui operasi konvolusi.

Penambahan Class Weight pada model Dense belum menghasilkan peningkatan kinerja dalam konfigurasi penelitian ini. Sementara itu, CNN dengan Class Weight memperoleh akurasi sebesar 98,65% dan F1-Score sebesar 0,9832 untuk kelas Bacterial Spot serta 0,9888 untuk kelas Healthy.

Dengan demikian, CNN dengan Class Weight merupakan konfigurasi terbaik di antara tiga eksperimen yang dilakukan.

Cara Menjalankan
Clone atau unduh repositori:
bash
git clone https://github.com/abidsabrizaki-arch/JST_KELOMPOK11

Masuk ke direktori repositori:
bash
cd REPOSITORY

Instal Python dan pustaka yang dibutuhkan:
bash
pip install numpy pandas matplotlib seaborn scikit-learn tensorflow pillow jupyter

Pastikan dataset PlantVillage telah diunduh dan citra daun paprika dari kelas Bacterial Spot dan Healthy tersedia sesuai struktur direktori yang digunakan pada notebook.
Jalankan Jupyter Notebook:
bash
jupyter notebook

Buka notebook penelitian dan jalankan seluruh sel secara berurutan dari atas ke bawah.

Notebook akan menjalankan tahapan pemuatan dataset, prapemrosesan citra, pembagian data training, validation, dan testing, perancangan model Dense dan CNN, pelatihan menggunakan Backpropagation, penerapan Class Weight, serta evaluasi dan visualisasi hasil klasifikasi.

Catatan: Jika notebook menggunakan Google Colab, dataset dapat disiapkan melalui Google Drive atau diunduh langsung dari repositori sumber sesuai jalur direktori yang ditentukan dalam notebook.

 vol. 12, no. 9, Art. no. 1176, 2026.
D. E. Rumelhart, G. E. Hinton, and R. J. Williams, “Learning representations by back-propagating errors,” Nature, vol. 323, pp. 533–536, 1986.
