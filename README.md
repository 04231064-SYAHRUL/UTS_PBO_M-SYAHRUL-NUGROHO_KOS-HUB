# 🏢 Kost-Hub — Sistem Manajemen Kos Mahasiswa
![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white)
![OOP](https://img.shields.io/badge/Paradigma-OOP-blue?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Selesai-success?style=for-the-badge)
![ITK](https://img.shields.io/badge/Institut-Teknologi%20Kalimantan-orange?style=for-the-badge)

Ujian Tengah Semester — Pemrograman Berorientasi Objek (TE2514027)
Semester Genap 2025/2026 · Program Studi Informatika
---

## 👤 Identitas
| Keterangan | Detail |
| :--- | :--- |
| **Nama** | M. Syahrul Nugroho |
| **NIM** | 04231064 |
| **Kelas** | B |
| **Tema** | Kost-Hub (Sistem Manajemen Kos Mahasiswa) |
| **Dosen** | Himawan Wicaksono, S.ST., M.T. |

---

## 📋 Deskripsi Proyek
**Kost-Hub** adalah simulasi sistem manajemen persewaan kos berbasis konsol yang dibangun menggunakan bahasa pemrograman **Kotlin** dengan menerapkan paradigma **Pemrograman Berorientasi Objek (OOP)**. 

Sistem ini mensimulasikan interaksi antara penyewa, kamar, dan pemilik kos—mulai dari verifikasi ketersediaan kamar, pengecekan saldo penyewa, hingga pencatatan pendapatan pemilik kos secara otomatis dan transparan. Proyek ini dirancang untuk membuktikan implementasi **Enkapsulasi**: di mana data krusial seperti saldo penyewa dan pendapatan pemilik tidak dapat dimanipulasi secara ilegal, melainkan harus melalui fungsi validasi yang ketat.

---

## 🏗️ Struktur Kelas
Sistem ini terdiri dari entitas utama yang saling berinteraksi melalui kontroler transaksi.

```mermaid
classDiagram
    class TransaksiKos {
        +pesanKamar(p: Penyewa, k: Kamar)
        +bayarTagihan(p: Penyewa, b: BapakKos, k: Kamar)
    }
    class Penyewa {
        +nama: String
        -saldo: Int
        +bayar(jumlah: Int) Boolean
    }
    class Kamar {
        +nomor: String
        +harga: Int
        -status: StatusKamar
        +pesan() Boolean
    }
    class BapakKos {
        +nama: String
        -pendapatan: Int
        +tambahPendapatan(jumlah: Int)
    }

    TransaksiKos ..> Penyewa : manages
    TransaksiKos ..> Kamar : validates
    TransaksiKos ..> BapakKos : updates
