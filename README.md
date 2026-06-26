<div align="center">

# 🐍 Snake Game (Turtle Graphics)

![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Turtle](https://img.shields.io/badge/Graphics-Turtle-green?style=for-the-badge&logo=python&logoColor=white)
![Platform](https://img.shields.io/badge/Platform-Windows-0078D6?style=for-the-badge&logo=windows&logoColor=white)
![Repo Size](https://img.shields.io/github/repo-size/useripx/38-Snake-Game?style=for-the-badge&color=blue)
![Version](https://img.shields.io/badge/Version-1.0-blue?style=for-the-badge)
![License](https://img.shields.io/badge/License-Free-green?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Selesai-brightgreen?style=for-the-badge)
![PyInstaller](https://img.shields.io/badge/Build-PyInstaller-orange?style=for-the-badge)
![Semester](https://img.shields.io/badge/Semester-1-blueviolet?style=for-the-badge)

**Implementasi permainan klasik Snake Game menggunakan pustaka grafis bawaan Python `turtle`, lengkap dengan mekanik *screen wrapping*, deteksi tabrakan, dan sistem makan makanan.**

*Dibuat oleh Yogi Ario Pratama — NPM: 2313020004 — Proyek Semester 1*

---

</div>

## 📖 Deskripsi

**Proyek 38 (Snake Game)** adalah rekreasi permainan ular legendaris (*Snake*) yang dibangun sepenuhnya menggunakan modul grafis bawaan Python bernama `turtle`. Pemain mengendalikan seekor ular berwarna biru yang bergerak di atas kanvas hitam berukuran 1000×800 piksel, dengan tujuan memakan makanan berwarna merah yang muncul secara acak di layar.

Setiap kali ular berhasil memakan makanan, tubuhnya akan bertambah panjang satu segmen. Permainan akan otomatis *reset* apabila kepala ular menabrak tubuhnya sendiri (*self-collision*). Uniknya, permainan ini mengimplementasikan fitur *screen wrapping* — jika ular keluar dari sisi kanan layar, ia akan muncul kembali dari sisi kiri, dan sebaliknya (berlaku juga untuk arah atas-bawah).

## ✨ Fitur Utama

- 🎮 **Kontrol Keyboard** — Navigasi ular menggunakan tombol panah (↑ ↓ ← →) melalui event listener `screen.onkey()`.
- 🔄 **Screen Wrapping** — Ular tidak berhenti di tepi layar melainkan muncul kembali dari sisi berlawanan, menjadikan permainan lebih dinamis.
- 💥 **Self-Collision Detection** — Permainan langsung di-*reset* jika kepala ular mengenai segmen tubuhnya sendiri, menggunakan pengecekan `new_head in snake[:-1]`.
- 🍎 **Sistem Makanan Acak** — Makanan berbentuk lingkaran merah akan muncul pada koordinat acak menggunakan `random.randint`. Deteksi memakan dihitung dari jarak Euclidean antara kepala dan posisi makanan.
- ⚡ **Optimasi Render** — Menggunakan `screen.tracer(0)` untuk menonaktifkan animasi otomatis dan `pen.stamp()` untuk menggambar ular secara efisien tanpa *flickering*.

## 📁 Struktur Proyek

```
38 Game Ular Tangga/
├── main.py         # Source code utama Snake Game (Turtle Graphics)
├── main.spec       # Konfigurasi build PyInstaller
├── icon.ico        # Icon aplikasi
├── build/          # Direktori build sementara
└── dist/           # Distribusi executable (.exe)
```

## 🚀 Cara Menjalankan

### Prasyarat

- **Python 3.x** terinstal di komputer Anda.
- Tidak memerlukan pustaka pihak ketiga (modul `turtle` dan `random` sudah merupakan bagian dari *Standard Library* Python).

### Menjalankan Program

Arahkan terminal ke direktori ini, lalu jalankan:

```bash
python main.py
```

### Cara Bermain

| Tombol | Aksi |
|--------|------|
| ↑ (Up) | Gerak ke atas |
| ↓ (Down) | Gerak ke bawah |
| ← (Left) | Gerak ke kiri |
| → (Right) | Gerak ke kanan |

- **Tujuan:** Makan sebanyak mungkin makanan merah untuk memperpanjang tubuh ular.
- **Game Over:** Terjadi saat kepala ular menabrak segmen tubuhnya sendiri (permainan langsung direset otomatis).

## 🛠️ Teknologi

| Komponen | Detail |
|----------|--------|
| Bahasa | Python 3.x |
| Grafis | `turtle` (Built-in Graphics Library) |
| Randomisasi | `random.randint` untuk posisi makanan |
| Rendering | `turtle.Turtle.stamp()` + `screen.tracer(0)` |
| Event Handling | `screen.onkey()` + `screen.listen()` |
| Build Tool | PyInstaller |

---

## 👤 Author & Kontak

**Yogi Ario Pratama**

Jika Anda memiliki pertanyaan seputar kode ini atau ingin berdiskusi, silakan hubungi saya melalui WhatsApp:
📱 **[Chat via WhatsApp (wa.me/6281358113087)](https://wa.me/6281358113087)**

---

### 💖 Donasi

Dukungan Anda sangat berarti agar saya dapat terus semangat belajar dan mengembangkan proyek-proyek open-source lainnya. Jika berkenan memberikan donasi/apresiasi, Anda dapat menyalurkannya melalui:

💳 **Bank Seabank**

- No Rekening: **901497113744**
- Atas Nama: **Yogi Ario Pratama**

---

<div align="center">

*Proyek Mata Kuliah — Semester 1 — Teknik Informatika UNP*

</div>
