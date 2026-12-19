# 🏥 AKA Healthcare — Alokasi Pasien dengan 0/1 Knapsack

[![Website](https://img.shields.io/badge/Website-Open%20Live%20Demo-087F8C?logo=netlify&logoColor=white)](https://akahealthcare.netlify.app/)
![JavaScript](https://img.shields.io/badge/JavaScript-ES2020-F7DF1E?logo=javascript&logoColor=222) ![HTML5](https://img.shields.io/badge/HTML5-interface-E34F26?logo=html5&logoColor=white) ![CSS3](https://img.shields.io/badge/CSS3-responsive-1572B6?logo=css3&logoColor=white)

Aplikasi pembelajaran untuk menentukan kombinasi pasien dengan total skor prioritas simulasi tertinggi dalam kapasitas bed-day terbatas. Website membandingkan algoritma iteratif bottom-up dan rekursif dengan memoization melalui hasil alokasi, tabel, dan grafik waktu.

**🌐 Website publik:** [akahealthcare.netlify.app](https://akahealthcare.netlify.app/)

Buka tautan tersebut dari laptop atau ponsel. Dataset dimuat otomatis dan perhitungan berjalan di browser. Tidak diperlukan instalasi untuk mencoba versi publik.

> **Catatan:** Skor prioritas adalah asumsi simulasi untuk pembelajaran algoritma. Aplikasi ini tidak ditujukan untuk triase atau pengambilan keputusan klinis.

## 📋 Tentang proyek

Proyek Tugas Besar Analisis Kompleksitas Algoritma, Topik 103 — 0/1 Knapsack, bidang Kesehatan.

**Kelompok 15 · IF-49-01 · LDS**

- 1012500125 — Muhamad Habibi Nur Rahman
- 1012500395 — Aulya Zhalzabillah

Setiap pasien dapat dipilih satu kali atau dilewati. Lama rawat menjadi bobot, kapasitas bed-day menjadi batas, dan skor simulasi menjadi nilai yang dimaksimalkan.

## 🎛️ Fitur

- Dataset dimuat otomatis dari berkas proyek.
- Pilihan algoritma iteratif dan rekursif bermemoisasi.
- Pengaturan jumlah pasien dan kapasitas bed-day.
- Ringkasan skor, kapasitas terpakai, pasien terpilih, waktu, dan rincian alokasi.
- Grafik serta tabel perbandingan waktu pada beberapa ukuran input.
- Skenario dataset, kasus ringan, dan kasus padat untuk membandingkan jumlah state.
- Antarmuka responsif untuk laptop dan ponsel.

## 🚀 Cara menggunakan website publik

1. Buka [website AKA Healthcare](https://akahealthcare.netlify.app/).
2. Tunggu status dataset menyatakan aktif.
3. Pilih **Algoritma solusi**, lalu isi **Ukuran input** (1–1.000 pasien) dan **Kapasitas** (5–200 bed-day).
4. Klik **Cari alokasi pasien** untuk melihat hasil dan ringkasan.
5. Pilih **Pola data perbandingan**, lalu klik **Bandingkan waktu**.
6. Baca grafik dan tabel. Sumbu X menunjukkan jumlah pasien, sumbu Y menunjukkan waktu dalam milidetik. Biru menandai iteratif dan jingga menandai rekursif.
7. Buka **Rincian pasien** untuk melihat bobot, skor, dan status alokasi.

Waktu dapat berbeda menurut perangkat, browser, dan beban sistem. Setiap titik memakai rata-rata lima pengukuran setelah satu pemanasan.

## 📦 Menjalankan proyek secara lokal

1. Pilih **Code → Download ZIP** di GitHub dan ekstrak berkasnya.
2. Pastikan struktur folder mengikuti bagian berikut. Pada repository saat ini, CSV berada di root. Buat folder data dan pindahkan healthcare_dataset.csv ke dalamnya agar sesuai dengan path yang dibaca script.js.
3. Buka Terminal di folder proyek.

**macOS / Linux**

~~~bash
cd /lokasi/folder/proyek
mkdir -p data
mv healthcare_dataset.csv data/
python3 -m http.server 8000
~~~

**Windows PowerShell**

~~~powershell
cd C:\lokasi\folder\proyek
mkdir data
Move-Item healthcare_dataset.csv data/
py -m http.server 8000
~~~

4. Buka http://localhost:8000 di browser. Biarkan server berjalan selama website digunakan. Tekan Ctrl+C untuk menghentikannya.

Jika CSV sudah berada di folder data/, lewati perintah pembuatan folder dan pemindahan berkas. Membuka index.html melalui file:// dapat membuat browser memblokir pemuatan CSV.

## 🗂️ Struktur yang diperlukan aplikasi

~~~text
proyek/
├── index.html
├── style.css
├── script.js
├── data/
│   └── healthcare_dataset.csv
└── README.md
~~~

| Berkas | Fungsi |
| --- | --- |
| index.html | Struktur antarmuka, formulir, tabel, dan grafik |
| style.css | Tampilan dan tata letak responsif |
| script.js | Pemuatan CSV, solver, pengukuran, grafik, dan interaksi |
| data/healthcare_dataset.csv | Sumber data simulasi |
| README.md | Dokumentasi proyek |

## ☁️ Deployment Netlify

Versi publik tersedia di [akahealthcare.netlify.app](https://akahealthcare.netlify.app/). Untuk memperbarui situs secara manual, siapkan folder dengan struktur di atas, lalu unggah ke bagian **Deploys** pada proyek Netlify yang sama. Pastikan index.html berada di root folder yang diunggah dan CSV berada di data/.

Setelah deploy, buka website dan periksa status dataset, tombol alokasi, serta grafik. Berkas yang dipublikasikan dapat diakses pengunjung. Gunakan dataset yang aman untuk dipublikasikan.

## 📊 Dataset dan pemetaan

Sumber data adalah [Healthcare Dataset (Kaggle)](https://www.kaggle.com/datasets/prasad22/healthcare-dataset). Aplikasi memproses hingga 1.000 baris pertama dan menggunakan kolom berikut.

| Kolom | Penggunaan |
| --- | --- |
| Name | Label pasien |
| Medical Condition | Kondisi yang ditampilkan |
| Date of Admission | Tanggal masuk |
| Discharge Date | Tanggal keluar |
| Admission Type | Dasar skor simulasi |

Bobot dihitung dari selisih tanggal keluar dan masuk, dengan durasi minimum 1 bed-day. Skor simulasi adalah Emergency 100, Urgent 80, Newborn 70, Elective 50, dan jenis lain 60.

## 🧮 Model dan kompleksitas

Untuk pasien ke-i, wᵢ adalah bobot, vᵢ skor, xᵢ keputusan 0 atau 1, dan W kapasitas.

~~~text
Maksimalkan jumlah(vᵢ × xᵢ)
Syarat: jumlah(wᵢ × xᵢ) ≤ W, xᵢ ∈ {0,1}
~~~

**Iteratif bottom-up** mengisi tabel DP untuk setiap pasien dan kapasitas.

~~~text
DP[0][c] = 0
Jika wᵢ > c: DP[i][c] = DP[i-1][c]
Jika wᵢ ≤ c: DP[i][c] = max(DP[i-1][c], vᵢ + DP[i-1][c-wᵢ])
~~~

Jumlah sel yang diisi adalah n(W+1). Waktu dan ruang tabel berorde O(nW). Rekonstruksi pasien memerlukan paling banyak n langkah.

**Rekursif top-down** membandingkan pilihan ambil dan lewati. Memoization menyimpan hasil state agar tidak dihitung ulang. Batas waktu terburuk O(nW), ruang memo O(nW), dan tumpukan rekursi O(n). Implementasi menyiapkan tabel memo berukuran (n+1)(W+1), termasuk pada kasus dengan sedikit state yang dikunjungi.

Counter iteratif menghitung sel DP, sedangkan counter rekursif menghitung state nonbasis yang belum tersimpan. Angka tersebut membantu membandingkan pekerjaan algoritma dan berbeda dari waktu aktual.

## ✅ Kesesuaian rubrik

| Komponen | Bobot | Implementasi |
| --- | ---: | --- |
| Iteratif | 25% | DP bottom-up dan rekonstruksi |
| Rekursif | 25% | Top-down dengan memoization |
| Variasi input | 15% | Ukuran n dan kapasitas W dapat diatur |
| Grafik waktu | 10% | Dua seri waktu pada grafik |
| Analisis perbandingan | 15% | Tabel waktu, state, dan skenario |
| Presentasi | 10% | Antarmuka dan dokumentasi |

Bobot merupakan komponen penilaian tugas. Laporan formal dikumpulkan sesuai ketentuan perkuliahan.

## 🔄 Alur aplikasi

~~~mermaid
flowchart TD
  A[Buka website] --> B[Muat CSV dari folder data]
  B --> C[Hitung bobot dan skor simulasi]
  C --> D[Tampilkan status dataset]
  D --> E{Pilih tindakan}
  E -->|Cari alokasi| F[Jalankan solver dan rekonstruksi]
  F --> G[Tampilkan ringkasan dan rincian]
  E -->|Bandingkan waktu| H[Ukur kedua algoritma]
  H --> I[Tampilkan tabel dan grafik]
~~~

## 🔎 Referensi

- [Healthcare Dataset — Kaggle](https://www.kaggle.com/datasets/prasad22/healthcare-dataset)
- Deskripsi Tugas Besar Analisis Kompleksitas Algoritma, Semester Ganjil 2026/2027.
- Topik 103 — 0/1 Knapsack, Kesehatan.
