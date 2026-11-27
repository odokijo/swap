apa gunanya swap di dalam ssh ?

       Swap sebenarnya bukan fitur di dalam SSH, melainkan ruang di disk pada sistem operasi (umumnya Linux di server/VPS) yang berfungsi sebagai cadangan RAM saat RAM fisik penuh. Namun, swap sangat membantu menjaga sesi SSH dan server tetap hidup saat beban memori melonjak.

Kegunaan Swap Terkait Sesi SSH & Server

• Mencegah sesi SSH terputus atau hang: Saat Anda menjalankan perintah berat lewat SSH (misalnya build aplikasi, kompresi data, atau update paket) dan RAM habis, swap memberi ruang darurat agar sistem tidak langsung freeze atau mematikan proses penting (termasuk daemon SSH).

• Menghindari Out of Memory (OOM) crash: Kernel Linux dapat memindahkan data RAM yang jarang dipakai ke swap, sehingga aplikasi atau proses yang sedang berjalan lewat SSH tidak langsung mati mendadak.

• Memberi waktu untuk monitoring dan perbaikan: Jika server mulai melambat saat dipantau via SSH, swap membantu menahan sistem tetap responsif sementara Anda mengecek atau menghentikan proses bermasalah.

Catatan Penting

• Lebih lambat dari RAM: Swap menggunakan disk/SSD, sehingga kecepatannya jauh di bawah RAM fisik dan tidak menggantikan kebutuhan RAM utama.

• Cek swap via SSH: Anda bisa melihat status swap di server dengan perintah `free -m` atau `cat /proc/swaps`.
Untuk penjelasan lebih rinci mengenai cara kerja dan pengaturan ukurannya, lihat panduan Rumahweb atau IDN.
Rumahweb Indonesia

Swap Memory: Pengertian, Fungsi dan Cara Cek Kapasitas Swap
July 30, 2024 — Swap memory: ruang di hard drive/hard disk sebagai perpanjangan/cadangan RAM pada Linux saat RAM penuh. Fungsi: memperluas kapasitas memory (virtual memory), me...

ID-Networkers
Swap Memory di Linux: Kapan Perlu dan Kapan Harus Dimatikan?
22 Mei 2025 — Di satu sisi, swap bisa jadi penjaga sesi saat RAM kritis. Misal, kamu buka terlalu banyak tab browser, RAM habis, swap langsung ambil alih.

kosmo.id
Linux Swap - Kosmo
27 Agu 2025 — Kenapa Harus Pakai Swap? · Backup RAM → Swap jadi “cadangan” RAM, biar sistem nggak langsung nge-freeze saat RAM penuh. · Hibernasi → Kalau ...
YouTube·arfy slowy
1m

[Linux] Swap Memory
YouTube·ComputerNetworkingNotes
5m
Linux swap space Explained with Examples
YouTube·CodeLucky
9:42
Linux Swap Space Explained: Increase Performance & Prevent ...
        
       
bagaimana cara pasang swap di vps ?

Berikut adalah langkah-langkah memasang swap file di VPS berbasis Linux (seperti Ubuntu atau Debian) melalui SSH.

1. Cek Swap dan Kapasitas Disk

Login ke VPS via SSH, lalu periksa apakah swap sudah aktif dan pastikan ruang disk mencukupi:
```bash
sudo swapon --show
df -h```
Gunakan kode dengan hati-hati.

2. Buat File Swap

Alokasikan ukuran file swap (contoh di bawah membuat swap 2 GB; ganti 2G sesuai kebutuhan Anda):
```bash
sudo fallocate -l 2G /swapfile```
Gunakan kode dengan hati-hati.
(Jika perintah fallocate tidak didukung di sistem Anda, gunakan: `sudo dd if=/dev/zero of=/swapfile bs=1M count=2048`)

3. Atur Izin Akses File

Ubah hak akses agar hanya pengguna root yang bisa membaca dan menulis file swap demi keamanan:
```bash
sudo chmod 600 /swapfile```
Gunakan kode dengan hati-hati.

4. Format dan Aktifkan Swap

Jadikan file tersebut sebagai area swap dan langsung aktifkan:
```bash
sudo mkswap /swapfile
sudo swapon /swapfile```
Gunakan kode dengan hati-hati.

5. Buat Swap Permanen (Saat Reboot)

Agar swap otomatis aktif kembali setiap kali VPS di-restart, tambahkan entri ke file /etc/fstab:
```bash
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab```
Gunakan kode dengan hati-hati.

6. Verifikasi Hasil

Pastikan swap sudah terbaca dan aktif di sistem:
```bash
free -h```
Gunakan kode dengan hati-hati.

Pengaturan Tambahan (Opsional)

Agar VPS tidak terlalu sering menggunakan swap (yang lebih lambat dari RAM) kecuali benar-benar mendesak, atur nilai swappiness ke 10 (default biasanya 60):
```bash
sudo sysctl vm.swappiness=10
echo 'vm.swappiness=10' | sudo tee -a /etc/sysctl.conf```
Gunakan kode dengan hati-hati.

(Catatan: Metode di atas berlaku untuk VPS berbasis KVM. Pada beberapa VPS berbasis OpenVZ, pengaturan swap dikelola langsung oleh penyedia layanan dan tidak bisa dibuat manual dari dalam OS).

Jika ingin panduan yang lebih spesifik, beri tahu saya:
• Sistem operasi VPS (Ubuntu, Debian, AlmaLinux, dll.)
• Kapasitas RAM VPS saat ini
Saya bisa bantu hitungkan ukuran swap dan nilai swappiness yang paling pas.

Untuk AWS Lightsail 1 GB RAM dengan Ubuntu 24.04, ukuran swap yang paling ideal adalah 2 GB (2 kali kapasitas RAM) dengan nilai vm.swappiness=10 serta vm.vfs_cache_pressure=50.
Instance Lightsail menggunakan virtualisasi KVM dan SSD NVMe, sehingga metode swap file berjalan dengan baik dan cukup responsif saat RAM 1 GB penuh.

Langkah Pemasangan Swap 2 GB di Ubuntu 24.04

Jalankan perintah berikut secara berurutan di terminal SSH Anda:
1. Buat file swap 2 GB dan atur izin keamanan:
```bash
sudo fallocate -l 2G /swapfile && sudo chmod 600 /swapfile```
Gunakan kode dengan hati-hati.

2. Format menjadi area swap dan aktifkan:
```bash
sudo mkswap /swapfile && sudo swapon /swapfile```
Gunakan kode dengan hati-hati.

3. Simpan pengaturan agar permanen setelah reboot:
```bash
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab```
Gunakan kode dengan hati-hati.

4. Optimasi penggunaan memori untuk VPS 1 GB:
Nilai swappiness=10 membuat Ubuntu hanya memakai swap saat RAM hampir habis, sedangkan vfs_cache_pressure=50 menjaga cache sistem file tetap efisien tanpa membebani disk.
```bash
sudo sysctl vm.swappiness=10
sudo sysctl vm.vfs_cache_pressure=50
echo -e 'vm.swappiness=10\nvm.vfs_cache_pressure=50' | sudo tee -a /etc/sysctl.conf```
Gunakan kode dengan hati-hati.

5. Cek status akhir:
```bash
free -h```
Gunakan kode dengan hati-hati.
(Pastikan pada baris Swap: sudah muncul 2.0Gi)

Catatan Khusus AWS Lightsail 1 GB

• Kapasitas SSD: Paket Lightsail 1 GB biasanya memiliki disk 40 GB (atau 20 GB pada paket lama), sehingga mengambil 2 GB untuk swap sangat aman dan menyisakan ruang luas untuk aplikasi.

• Batas Beban: Swap sangat efektif mencegah crash saat menjalankan apt update, composer, npm build, atau lonjakan trafik sesaat, tetapi tetap tidak disarankan menjalankan database berat (seperti MySQL/PostgreSQL skala besar) bersamaan dengan aplikasi web berat pada RAM 1 GB
