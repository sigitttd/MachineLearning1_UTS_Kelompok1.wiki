**Klasterisasi**

Klasterisasi adalah metode pengelompokan data yang bertujuan untuk mengelompokkan data yang serupa ke dalam satu kelompok dan data yang berbeda ke dalam kelompok yang berbeda pula[1]. Klasterisasi berguna untuk memahami struktur data, mengidentifikasi pola, dan mempermudah analisis data[3]. Jenis-jenis klasterisasi antara lain:

- Hierarchical Clustering : Metode klasterisasi yang mengelompokkan data secara bertahap dari kelompok yang lebih kecil ke kelompok yang lebih besar[3].
- Partitioning Clustering : Metode klasterisasi yang membagi data ke dalam kelompok-kelompok yang saling tidak tumpang tindih[3].
- Density-Based Clustering : Metode klasterisasi yang mengelompokkan data berdasarkan kepadatan data[3].

**K-means Clustering**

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