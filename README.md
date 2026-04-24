# 🏢 KOST-HUB: Sistem Manajemen Kos Mahasiswa
**UJIAN TENGAH SEMESTER - PEMROGRAMAN BERORIENTASI OBJEK**

---

## 👤 Identitas Mahasiswa
* **Nama** : M. Syahrul Nugroho
* **NIM** : 04231064
* **Prodi**: Teknik elektro

---

## 📝 Deskripsi Proyek
**Kost-Hub** adalah aplikasi berbasis konsol yang dirancang untuk mengelola transaksi penyewaan kamar kos. Program ini fokus pada implementasi **Prinsip Enkapsulasi** dalam Pemrograman Berorientasi Objek (OOP).

### Fitur Utama:
* **Manajemen Saldo**: Saldo penyewa terlindungi dan hanya bisa dikurangi melalui validasi pembayaran.
* **Status Kamar Real-time**: Menghindari pemesanan ganda (*double booking*).
* **Manajemen Pendapatan**: Akumulasi pendapatan pemilik kos yang tercatat secara otomatis setelah transaksi sukses.

---

## ⚙️ Implementasi OOP
Program ini menonjolkan penggunaan:
1. **Encapsulation**: Menggunakan `private set` pada atribut krusial seperti saldo dan status kamar.
2. **Enum Class**: Untuk standarisasi status ketersediaan kamar.
3. **Control Logic**: Validasi berlapis pada proses transaksi antara Penyewa, Kamar, dan Pemilik.

---

## 🚀 Skenario Pengujian
Program ini mencakup dua skenario utama:
1. **Skenario Gagal**: Mencoba memesan kamar yang sudah terisi atau melakukan pembayaran dengan saldo tidak mencukupi.
2. **Skenario Sukses**: Proses pemesanan dan pembayaran berjalan lancar hingga saldo terpotong dan pendapatan pemilik bertambah.

---

## 🛠️ Cara Menjalankan
1. Pastikan Anda memiliki JDK terinstal.
2. Clone repositori ini.
3. Jalankan file `DIAGRAM final.KT.txt` (atau ganti ekstensi ke `.kt`) di IDE seperti IntelliJ IDEA.
