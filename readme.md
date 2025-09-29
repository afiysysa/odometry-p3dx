Simulasi Odometri Robot Diferensial dengan CoppeliaSim
Sebuah skrip Python yang terhubung dengan simulator CoppeliaSim untuk menghitung dan memvisualisasikan odometri dari sebuah robot differential drive. Skrip ini mengambil data kecepatan roda secara real-time dari simulator, menerapkan model kinematika maju, dan menghasilkan plot lintasan robot. Proyek ini dapat digunakan untuk studi dan validasi model kinematika robot dalam lingkungan simulasi.

## Fitur
Koneksi Real-time: Terhubung langsung ke CoppeliaSim yang sedang berjalan menggunakan ZMQ Remote API.

Perhitungan Kinematika: Mengimplementasikan model kinematika differential drive untuk mengestimasi posisi (x, y) dan orientasi (yaw) robot.

Visualisasi Ganda: Menghasilkan dua jenis plot menggunakan Matplotlib untuk analisis yang komprehensif:

Plot lintasan 2D (X-Y) dari pergerakan robot.

Plot time-series untuk posisi X, posisi Y, dan sudut Yaw terhadap waktu.

Output Otomatis: Secara otomatis menyimpan hasil visualisasi sebagai file gambar .png dengan nama unik berbasis timestamp.

## Prasyarat
Python 3.x

CoppeliaSim

Library Python: NumPy, Matplotlib, dan coppeliasim_zmqremoteapi_client.

## Cara Menjalankan
Dapatkan Skrip
Pastikan Anda memiliki file odometry.py di direktori kerja Anda.

Instal Dependensi
Disarankan untuk menggunakan virtual environment. Buka terminal dan jalankan:

Bash

pip install numpy matplotlib coppeliasim_zmqremoteapi_client
Siapkan Simulator

Buka aplikasi CoppeliaSim.

Muat sebuah scene yang berisi model robot differential drive (contoh: Pioneer 3-DX).

Pastikan nama objek untuk motor kanan dan kiri adalah /rightMotor dan /leftMotor sesuai dengan yang ada di skrip.

Jalankan Skrip
Eksekusi skrip utama dari terminal. Skrip ini akan secara otomatis memulai simulasi di CoppeliaSim.

Bash

python odometry.py
Setelah eksekusi selesai (sekitar 5 detik), dua file gambar plot akan tersimpan di direktori Anda.

Author : Asy-Syifa Mahardika Ghofur 5022221111