Unsupervised learning adalah suatu pendekatan dalam machine learning di mana model atau algoritma diberikan data tanpa label atau anotasi yang jelas. Dalam unsupervised learning, tujuan utamanya adalah untuk menemukan pola atau struktur tersembunyi dalam data tanpa panduan atau petunjuk eksternal.

Dengan kata lain, algoritma unsupervised learning berusaha untuk mengelompokkan atau menggolongkan data tanpa memiliki informasi sebelumnya tentang kelas atau kategori yang diharapkan. Salah satu tugas umum dalam unsupervised learning adalah pengelompokan data, di mana algoritma mencoba untuk mengelompokkan data ke dalam kategori atau kluster yang serupa berdasarkan kesamaan fitur.

Ada beberapa jenis unsupervised learning yang umum digunakan dalam machine learning. Dua jenis utama adalah clustering (pengelompokan) dan dimensionality reduction (pengurangan dimensi). Berikut adalah penjelasan singkat tentang keduanya:

1) Clustering (Pengelompokan):

a) K-Means Clustering: Algoritma ini mencoba untuk membagi data ke dalam k kelompok atau kluster berdasarkan kemiripan fitur. Setiap kelompok memiliki pusat massa sendiri.
b) Hierarchical Clustering: Pendekatan ini membangun hirarki kelompok, mulai dari satu titik hingga seluruh dataset. Dua jenis hierarchical clustering adalah agglomerative (menggabungkan kelompok) dan divisive (memisahkan kelompok).

2) Dimensionality Reduction (Pengurangan Dimensi):

a) Principal Component Analysis (PCA): Mengurangi dimensi data dengan mengidentifikasi arah utama variasi. Komponen utama tersebut dapat digunakan untuk merepresentasikan data dengan jumlah dimensi yang lebih rendah.
b) t-Distributed Stochastic Neighbor Embedding (t-SNE): Digunakan untuk memetakan data ke dalam ruang yang lebih rendah dimensi, dengan mempertahankan struktur jarak relatif antara poin-poin data.
c) Autoencoders: Jenis neural network yang digunakan untuk pengurangan dimensi dengan meretas data ke dalam representasi yang lebih kompak.

PCA
PCA atau Principal Component Analysis (Analisis Komponen Utama), adalah sebuah teknik dalam statistika dan machine learning yang digunakan untuk mengurangi dimensi dari dataset yang kompleks, sambil mempertahankan informasi yang paling signifikan. PCA bertujuan untuk mengidentifikasi arah-arah (komponen-komponen utama) dalam data yang memiliki variasi maksimum.

Principal Component Analysis (PCA) memiliki beberapa kegunaan penting dalam analisis data dan machine learning, terutama dalam konteks pengurangan dimensi. Berikut adalah beberapa kegunaan utama PCA:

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

1) Standardisasi Data: Memastikan bahwa semua variabel dalam dataset memiliki skala yang serupa, sehingga tidak ada variabel yang mendominasi yang lainnya.

2) Perhitungan Matriks Kovarian: Matriks kovarian digunakan untuk menilai hubungan antara variabel-variabel dalam dataset.

3) Perhitungan Vektor dan Nilai Eigen: Melalui analisis nilai dan vektor eigen dari matriks kovarian, PCA menemukan komponen-komponen utama, yaitu arah-arah di mana data memiliki variasi maksimum.

4) Proyeksi Data ke dalam Ruang Komponen Utama: Data asli diproyeksikan ke dalam ruang yang terdefinisi oleh komponen-komponen utama yang telah diidentifikasi.


Unsupervise Learning : https://www.jurnal.iaii.or.id/index.php/RESTI/article/view/3552
PCA : https://ojs.uma.ac.id/index.php/jite/article/view/3132