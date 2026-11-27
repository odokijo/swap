# Panduan Pasang Swap Memory di VPS (Ubuntu 24.04)

Panduan singkat menambahkan **Swap File 2 GB** pada VPS (termasuk **AWS Lightsail 1 GB RAM**) agar sesi SSH tidak mudah *hang* atau *crash* saat RAM fisik penuh.

> [!NOTE]
> **Apa itu Swap?**
> Swap adalah ruang pada penyimpanan disk (SSD) yang dipakai sistem operasi sebagai cadangan darurat ketika RAM utama penuh.

---

## 📋 Prasyarat

* Akses **SSH** ke VPS dengan hak akses `sudo` atau `root`.
* Virtualisasi berbasis **KVM** (seperti AWS Lightsail, DigitalOcean, Vultr).
* Ruang disk kosong minimal **2 GB** (cek dengan perintah `df -h`).

---

## 🚀 Langkah Pemasangan (Swap 2 GB)

### 1. Cek Status Swap & Kapasitas Disk
Pastikan belum ada swap aktif dan sisa SSD mencukupi:

```bash
sudo swapon --show && \
df -h
```

### 2. Buat File Swap & Atur Izin Akses
Membuat file swap berukuran 2 GB dan membatasi aksesnya hanya untuk `root`:

```bash
sudo fallocate -l 2G /swapfile && \
sudo chmod 600 /swapfile
```

> [!TIP]
> Jika perintah `fallocate` gagal pada sistem tertentu, gunakan perintah alternatif berikut:
> ```bash
> sudo dd if=/dev/zero \
>   of=/swapfile \
>   bs=1M count=2048
> ```

### 3. Format dan Aktifkan Swap
Mengubah file menjadi partisi swap dan langsung mengaktifkannya:

```bash
sudo mkswap /swapfile && \
sudo swapon /swapfile
```

### 4. Buat Swap Permanen (Saat Reboot)
Menyimpan konfigurasi ke `/etc/fstab` agar swap otomatis aktif setelah VPS di-*restart*:

```bash
echo '/swapfile none swap sw 0 0' | \
  sudo tee -a /etc/fstab
```

> [!WARNING]
> **Hati-hati pada langkah ini!**
> Jangan salah ketik atau menghapus isi asli file `/etc/fstab`. Kesalahan penulisan pada file ini dapat menyebabkan VPS gagal *booting* saat di-*restart*. Pastikan menggunakan tanda `>>` atau `tee -a` (menambahkan baris, bukan menimpa file).

---

## ⚙️ Optimasi Memori (Khusus VPS 1 GB RAM)

Agar Ubuntu tidak terlalu sering memakai swap kecuali benar-benar mendesak, atur `swappiness=10` dan `vfs_cache_pressure=50`:

```bash
sudo sysctl vm.swappiness=10 && \
sudo sysctl vm.vfs_cache_pressure=50
```

Simpan pengaturan agar tetap berlaku permanen:

```bash
echo -e 'vm.swappiness=10\nvm.vfs_cache_pressure=50' | \
  sudo tee -a /etc/sysctl.conf
```

---

## ✅ Verifikasi Hasil

Jalankan perintah berikut untuk memastikan swap sebesar `2.0Gi` sudah aktif:

```bash
free -h
```

---

## 🗑️ Cara Menghapus Swap (Opsional)

> [!CAUTION]
> **Perhatian Sebelum Menghapus:**
> Pastikan penggunaan RAM sedang rendah sebelum mematikan swap agar proses yang berjalan tidak tiba-tiba berhenti (*Out of Memory*).

```bash
sudo swapoff -v /swapfile && \
sudo rm /swapfile
```

*(Jangan lupa hapus juga baris `/swapfile none swap sw 0 0` di dalam `/etc/fstab` menggunakan `sudo nano /etc/fstab`).*
