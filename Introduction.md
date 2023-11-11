## **Unsupervised learning**
Unsupervised learning atau pembelajaran tak terarah adalah teknik pembelajaran mesin di mana pengguna tidak perlu mengawasi modelnya. Sebaliknya, pembelajaran tak terarah memungkinkan model bekerja sendiri untuk menemukan pola dan informasi yang sebelumnya tidak terdeteksi, terutama yang berkaitan dengan data yang tidak berlabel.

Ada beberapa jenis unsupervised learning yang umum digunakan dalam machine learning. Dua jenis utama adalah clustering (pengelompokan) dan dimensionality reduction (pengurangan dimensi). Berikut adalah penjelasan singkat tentang keduanya:

1. Exclusive (Partitioning)
Dalam metode clustering yang satu ini, data dikelompokkan sedemikian rupa sehingga satu data hanya dapat dimiliki oleh satu kluster saja.

Contoh: K-means

2. Agglomerative
Dalam teknik clustering ini, setiap data adalah sebuah kluster. Penggabungan berulang antara dua kluster terdekat mengurangi jumlah kluster.

Contoh: Hierarchical cluster

3. Overlapping
Dalam teknik ini, himpunan fuzzy digunakan untuk mengelompokkan data. Setiap titik dapat dimiliki oleh dua kluster atau lebih dengan derajat keanggotaan yang berbeda.

Di sini, data akan dikaitkan dengan nilai keanggotaan yang sesuai.

Contoh: Fuzzy C-Means

4. Probabilistic
Teknik ini menggunakan distribusi probabilitas untuk membuat cluster

Contoh: Keyword di bawah ini

“sepatu pria.”
“sepatu wanita.”
“sarung tangan wanita.”
“sarung tangan pria.”
dapat dikelompokkan menjadi dua kategori “sepatu” dan “sarung tangan” atau “pria” dan “wanita.”

5. Association
Aturan asosiasi memungkinkan kamu untuk membuat asosiasi di antara objek data di dalam database besar. Teknik pembelajaran tak terarah ini adalah tentang menemukan hubungan yang menarik antara variabel dalam database besar. Misalnya, orang yang membeli rumah baru kemungkinan besar akan membeli perabotan baru.

Contoh lain:

Subkelompok pasien kanker yang dikelompokkan berdasarkan pengukuran ekspresi gen mereka
Kelompok pembelanja berdasarkan riwayat penelusuran dan pembelian mereka
Kelompok film berdasarkan peringkat yang diberikan oleh penonton film

## **PCA**
PCA adalah teknik statistik yang bertujuan untuk mengurangi dimensi dataset sambil mempertahankan struktur dan informasi esensialnya. Dengan memproyeksikan data dimensi tinggi ke subruang dimensi rendah, PCA membantu mengungkap fitur dan [pola paling signifikan yang ada dalam data.
Principal Component Analysis (PCA) memiliki beberapa kegunaan penting dalam analisis data dan machine learning, terutama dalam konteks pengurangan dimensi. 
Berikut adalah beberapa kegunaan utama PCA:

1) Pengurangan Dimensi:
Efisiensi Representasi Data: PCA membantu mengidentifikasi arah-arah utama variasi dalam data. Dengan memilih komponen utama yang paling penting, PCA memungkinkan kita merepresentasikan data dalam dimensi yang lebih rendah tanpa kehilangan sebagian besar informasi.

2) Visualisasi Data:
Visualisasi Ruang Dimensi Tinggi: PCA memungkinkan visualisasi data dalam ruang dimensi yang lebih rendah (biasanya dua atau tiga dimensi) sehingga kita dapat memahami struktur dan pola data dengan lebih baik. Ini terutama berguna ketika kita memiliki data dengan banyak fitur yang sulit untuk divisualisasikan.

3) Reduksi Noise:
Pengurangan Efek Noise: Komponen utama dalam PCA biasanya lebih terkait dengan variasi yang signifikan dalam data, sementara komponen yang kurang penting dapat dianggap sebagai noise. Dengan demikian, PCA dapat membantu mengurangi efek noise dalam data.

4) Praproses Data:
Praproses Sebagai Langkah Awal: PCA sering digunakan sebagai langkah praproses sebelum menerapkan algoritma machine learning lainnya. Dengan mengurangi dimensi data, PCA dapat membantu meningkatkan kinerja algoritma dan mengurangi risiko overfitting.

5) Identifikasi Fitur Penting:
Identifikasi Fitur Penting: PCA membantu mengidentifikasi fitur-fitur yang memberikan kontribusi signifikan terhadap variasi dalam data. Ini dapat berguna dalam pemilihan fitur, di mana kita dapat fokus pada fitur-fitur yang paling informatif.

6) Analisis Hubungan Antar Variabel:
Analisis Korelasi Antar Variabel: PCA dapat membantu mengidentifikasi korelasi dan hubungan antar variabel dalam data. Ini dapat memberikan wawasan tentang bagaimana variabel-variabel tersebut berinteraksi satu sama lain.

7) Ekstraksi Fitur:
Ekstraksi Fitur: PCA dapat digunakan untuk menghasilkan fitur-fitur baru yang merupakan kombinasi linear dari fitur-fitur asli. Fitur-fitur ini dapat digunakan sebagai input untuk model machine learning, dan mereka dapat mencerminkan aspek-aspek penting dari data.

Langkah-langkah utama dalam PCA adalah sebagai berikut:

1. Data Preprocessing: ini dimulai dengan standardisasi atau normalisasi dataset untuk memastikan bahwa setiap fitur berkontribusi secara proporsional terhadap analisis. Langkah ini melibatkan pemusatan rata-rata dan penskalaan data agar memiliki rata-rata nol dan varian satuan.

2. Perhitungan Matriks Kovarian: Langkah selanjutnya melibatkan komputasi matriks kovarians, yang mengukur hubungan antara pasangan variabel dalam kumpulan data. Matriks kovarian memberikan wawasan tentang kekuatan dan arah hubungan linier antar variabel.

3. Dekomposisi Nilai Eigen: Pada langkah ini, matriks kovarian didekomposisi menjadi vektor eigen dan nilai eigennya. Vektor eigen mewakili arah di mana data paling bervariasi, sedangkan nilai eigen menghitung jumlah varians yang dijelaskan oleh masing-masing vektor eigen.

4. Pemilihan Komponen Utama: Vektor eigen dengan nilai eigen tertinggi, dikenal sebagai komponen utama, menangkap variasi paling signifikan dalam data. Komponen utama ini membentuk sistem koordinat baru yang dapat secara efektif merepresentasikan data asli dalam ruang berdimensi lebih rendah.

5. Pengurangan Dimensi: Akhirnya, kumpulan data asli diproyeksikan ke komponen utama yang dipilih, sehingga mengurangi dimensinya. Jumlah komponen utama yang dipertahankan menentukan dimensi dari kumpulan data yang diubah.


Unsupervise Learning : https://greatnusa.com/artikel/unsupervised-learning-adalah/
PCA : https://lp2m.uma.ac.id/2023/06/14/principal-component-analysis-pca-definisi-dan-penjelasannya/

## **Klasterisasi**

Klasterisasi adalah metode pengelompokan data yang bertujuan untuk mengelompokkan data yang serupa ke dalam satu kelompok dan data yang berbeda ke dalam kelompok yang berbeda pula[1]. Klasterisasi berguna untuk memahami struktur data, mengidentifikasi pola, dan mempermudah analisis data[3]. Jenis-jenis klasterisasi antara lain:

- Hierarchical Clustering : Metode klasterisasi yang mengelompokkan data secara bertahap dari kelompok yang lebih kecil ke kelompok yang lebih besar[3].
- Partitioning Clustering : Metode klasterisasi yang membagi data ke dalam kelompok-kelompok yang saling tidak tumpang tindih[3].
- Density-Based Clustering : Metode klasterisasi yang mengelompokkan data berdasarkan kepadatan data[3].

## **K-means Clustering**

K-means Clustering adalah salah satu algoritma klasterisasi yang paling populer[2]. Algoritma ini bertujuan untuk membagi data ke dalam kelompok-kelompok yang saling tidak tumpang tindih, di mana setiap kelompok memiliki pusat kelompok (centroid) yang merupakan rata-rata dari data di dalam kelompok tersebut[1]. Langkah-langkah dalam K-means Clustering adalah sebagai berikut[5]:

1. Tentukan jumlah kelompok (K) yang diinginkan.
2. Pilih K titik acak sebagai pusat kelompok awal.
3. Hitung jarak antara setiap data dengan setiap pusat kelompok.
4. Masukkan setiap data ke dalam kelompok dengan pusat kelompok terdekat.
5. Hitung ulang pusat kelompok untuk setiap kelompok.
6. Ulangi langkah 3-5 hingga pusat kelompok tidak berubah atau iterasi telah mencapai batas tertentu.

K-means Clustering cocok digunakan untuk mengelompokkan data yang tidak memiliki label atau informasi kelompok sebelumnya[1]. Algoritma ini telah digunakan dalam berbagai bidang, seperti segmentasi pasar, pengolahan citra, dan astronomi[2]. Namun, K-means Clustering sensitif terhadap data yang berbeda-beda dan dapat memberikan hasil yang berbeda-beda jika data diubah sedikit saja[6]. Oleh karena itu, perlu dilakukan evaluasi hasil klasterisasi secara cermat. 

Sumber: 
- [1] https://statisticsbyjim.com/basics/k-means-clustering/
- [2] https://en.wikipedia.org/wiki/K-means_clustering
- [3] https://www.simplilearn.com/tutorials/machine-learning-tutorial/k-means-clustering-algorithm
- [4] https://www.edureka.co/blog/k-means-clustering/
- [5]https://towardsdatascience.com/understanding-k-means-clustering-in-machine-learning6a6e67336aa1
- [6] https://neptune.ai/blog/k-means-clustering