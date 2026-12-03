# Responsi PMK 3 – Mall Customers Clustering
Repository ini dibuat untuk memenuhi tugas Responsi mata kuliah Praktikum Matematika Komputasi 3, Program Studi S1 Matematika, Universitas Diponegoro.

## Deskripsi Proyek
Proyek ini bertujuan untuk melakukan pengelompokan pelanggan menggunakan metode clustering pada Mall Customer Segmentation Data. Pengelompokan dilakukan berdasarkan dua karakteristik pelanggan, yaitu pendapatan tahunan (*Annual Income*) dan skor belanja (*Spending Score*), untuk melihat pola segmentasi pelanggan.

## Dataset
Mall Customer Segmentation Data
Sumber: [Kaggle – Customer Segmentation Tutorial](https://www.kaggle.com/datasets/vjchoudhary7/customer-segmentation-tutorial-in-python)
Dataset terdiri dari 200 data pelanggan dengan lima atribut, yaitu CustomerID, Gender, Age, Annual Income, dan Spending Score.
Dalam analisis ini, fitur yang digunakan adalah:
- Annual Income (k$)
- Spending Score (1-100)

## Metode
Dua metode clustering yang digunakan dalam proyek ini adalah:
1. **K-Means Clustering**, mengelompokkan data berdasarkan jarak terhadap centroid.
2. **Agglomerative Hierarchical Clustering**, mengelompokkan data dengan menggabungkan cluster secara bertahap berdasarkan kedekatan antarcluster.

## Tahapan Analisis
1. Data preprocessing, meliputi pemeriksaan missing value, data duplikat, tipe data, dan nilai yang tidak sesuai.
2. Visualisasi data menggunakan histogram, boxplot, scatter plot, dan heatmap.
3. Pemilihan fitur serta pembagian data menjadi training (80%) dan testing (20%).
4. Standardisasi data menggunakan StandardScaler.
5. Penerapan K-Means dan Agglomerative Hierarchical Clustering.
6. Evaluasi dan perbandingan hasil clustering.

## Evaluasi
Evaluasi hasil clustering dilakukan menggunakan tiga metrik, yaitu:
- **Silhouette Score**, mengukur seberapa baik data dikelompokkan dalam clusternya.
- **Davies-Bouldin Index (DBI)**, mengukur tingkat kemiripan antarcluster.
- **Calinski-Harabasz Index (CHI)**, mengukur perbandingan variasi antarcluster dan variasi dalam cluster.

## File
`MARVELA RAFIDAH_24010124130097_KELAS B.ipynb` berisi kode Python, proses preprocessing, visualisasi data, penerapan metode clustering, hasil evaluasi, serta interpretasi dan perbandingan hasil kedua metode.
