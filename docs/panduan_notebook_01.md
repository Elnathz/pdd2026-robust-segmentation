# Panduan sederhana untuk notebook 01

Buka panduan ini berdampingan dengan notebook. Nomor sel dihitung dari paling atas, termasuk judul dan teks, mulai dari 1. Notebook 01 menyiapkan bagian yang dipakai berulang kali oleh notebook lain.

Notebook 01 memuat fungsi bersama dan pelatihan kedua arsitektur. Untuk membaca hasil seed 42 yang sudah ada, notebook 07 dan 08 memakai fingerprint dari sumber yang tercatat di Git.

## 01 Alat yang dipakai bersama

[01_shared_functions.ipynb](../notebooks/01_shared_functions.ipynb)

### Sel 2 · Baca aturan percobaan

Bagian ini membaca pengaturan dan mencari letak berkas data serta hasil. Dari sini notebook lain tahu kelas apa yang dipakai dan di mana foto serta anotasinya disimpan.

### Sel 4 · Siapkan gambar acuan dari anotasi

Bayangkan anotasi dataset seperti garis yang mengelilingi kerusakan. Bagian ini mengisi bagian dalam garis dengan angka kelas. Misalnya, Pothole memakai angka 4 dan latar belakang memakai angka 0. Jika dua area berbeda kelas bertumpuk, yang lebih kecil dipakai. Jika luasnya sama, angka kelas yang lebih rendah dipakai. Hasilnya adalah mask, yaitu gambar penanda kelas.

### Sel 6 · Ubah tampilan foto

E2 dan E4 kadang melihat foto yang dibuat kabur, berbintik, atau berubah kecerahan dan kontrasnya. Ketika diuji, semua model mendapat versi foto yang sama untuk setiap kondisi. T0 memakai foto asli. T4 menggabungkan perubahan yang dipakai pada kondisi T1, T2, dan T3.

### Sel 8 · Siapkan model dan nilai jawabannya

Bagian ini menyiapkan U-Net dan DeepLabV3+ agar bisa menebak kelas pada setiap piksel foto. Saat diberi nilai, jawaban model dibandingkan dengan gambar acuan pada foto yang sama. Foreground mIoU merata-ratakan nilai kecocokan untuk lima kelas kerusakan saja.

### Sel 10 · Periksa aturan dan simpan model pilihan

Bagian ini mengecek hasil uji coba singkat dan persetujuan tim untuk mengesahkan aturan penelitian. Saat U-Net dilatih, versi terbaik dipilih dari hasil validasi bersih. Kalau ada dua putaran yang nilainya sama-sama tertinggi, pilih yang lebih awal.

### Sel 16 · Siapkan pemeriksaan dengan contoh kecil

Bagian ini menyiapkan contoh untuk mengetahui apakah alat pembaca anotasi, pengubah foto, dan penghitung nilai bekerja sesuai aturan. Contohnya dibuat untuk pemeriksaan, tanpa memakai hasil dari pengujian penelitian.

### Sel 17 · Jalankan pemeriksaan jika 01 dibuka langsung

Kalau notebook 01 dijalankan sendiri, contoh pemeriksaan kecil tadi ikut dijalankan. Saat notebook lain memakai alat dari 01, bagian pemeriksaan ini dilewati. Uji coba singkat tetap dipakai untuk memeriksa apakah perangkat sanggup melatih model pada ukuran foto penelitian.

## Fungsi DeepLabV3+ di notebook 01

### Sel 12 · Siapkan aturan pelatihan E3 dan E4

Bagian ini membaca pengaturan yang khusus berlaku untuk E3 dan E4. Catatan hasil U-Net ikut dipakai untuk memastikan percobaannya bisa diperiksa bersama saat pengujian.

### Sel 13 · Simpan keadaan terakhir dan model terbaik

Bagian ini menyiapkan cara menyimpan hasil dan membukanya kembali. Jika pelatihan terputus, berkas `last.pt` menyimpan keadaan dari putaran terakhir yang selesai. Berkas `best.pt` menyimpan versi yang paling cocok dengan gambar acuan pada foto validasi bersih. Dua berkas ini bisa menyimpan putaran yang berbeda.

### Sel 14 · Tentukan kapan pelatihan selesai

DeepLabV3+ berhenti setelah 50 putaran atau setelah 10 putaran berturut-turut tanpa nilai validasi yang lebih tinggi. Aturan ini berlaku untuk E3 dan E4. Catatan putaran terbaik dan alasan berhenti diperiksa lagi di notebook 07.

## Lanjutkan membaca

Mulai dari [03 untuk gambar acuan](../notebooks/03_dataset_preprocessing.ipynb), [04 untuk perubahan foto](../notebooks/04_degradation_pipeline.ipynb), lalu [05 untuk U-Net](../notebooks/05_unet_training.ipynb) atau [06 untuk DeepLabV3+](../notebooks/06_deeplabv3plus_training.ipynb). Setelah itu, lanjutkan ke [07 untuk pengujian](../notebooks/07_model_evaluation.ipynb) dan [08 untuk hasil Bab 4](../notebooks/08_results_analysis.ipynb).
