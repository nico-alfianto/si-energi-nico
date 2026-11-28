# SI-ENERGI — Smart Integrated Energy

[![HTML](https://img.shields.io/badge/HTML-5-orange?style=flat-square)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![CSS](https://img.shields.io/badge/CSS-3-blue?style=flat-square)](https://developer.mozilla.org/en-US/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-ES6-yellow?style=flat-square)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![Chart.js](https://img.shields.io/badge/Chart.js-4.x-red?style=flat-square)](https://www.chartjs.org/)
[![Firebase](https://img.shields.io/badge/Firebase-Realtime_DB-FFCA28?style=flat-square)](https://firebase.google.com/)
[![Netlify](https://img.shields.io/badge/Deployed_on-Netlify-00C7B7?style=flat-square)](https://si-energi-nico.netlify.app/)
[![Status](https://img.shields.io/badge/Status-Prototype-success?style=flat-square)](https://si-energi-nico.netlify.app/)
[![License](https://img.shields.io/badge/License-Academic-lightgrey?style=flat-square)](https://github.com/alfntnico/si-energi)

**SI-ENERGI (Smart Integrated Energy)** merupakan purwarupa dasbor pengelolaan energi listrik berbasis Internet of Things (IoT) yang dirancang untuk Gedung 4 Lantai UBSI Bogor.

Sistem ini mengintegrasikan pemantauan konsumsi daya setiap ruangan, kendali beban otomatis, sistem peringatan dini, serta pemodelan distribusi energi antara Pembangkit Listrik Tenaga Surya (PLTS) dan Perusahaan Listrik Negara (PLN) dalam satu antarmuka terpadu.

Proyek ini merupakan luaran purwarupa dari gagasan karya tulis ilmiah **SI-ENERGI (Smart Integrated Energy)**.

---

## Informasi Proyek

| Keterangan | Tautan |
| --- | --- |
| **Live Demo** | [si-energi-nico.netlify.app](https://si-energi-nico.netlify.app/) |
| **Dokumen Lengkap** | [Google Drive](https://drive.google.com/drive/folders/1mtQTwQCtNViJ6gDUFC0sM-hQXZc3zjdM) |
| **Repository** | [GitHub](https://github.com/alfntnico/si-energi) |
| **Status Pengembangan** | Prototype |

---

## Fitur Utama

### 1. Portal Publik

Halaman utama yang dapat diakses tanpa autentikasi, ditujukan bagi dosen dan mahasiswa untuk memperoleh informasi kondisi energi kampus.

Fitur yang tersedia:

- Status energi listrik kampus secara keseluruhan.
- Informasi status peringatan sistem.
- Jumlah zona atau ruangan aktif.
- Pengumuman dan informasi kampus.
- Ringkasan kondisi ruangan berdasarkan lantai.

### 2. Visualisasi Aliran Energi (PLTS vs PLN)

Visualisasi distribusi energi listrik menggunakan konsep *hybrid energy system* yang menggabungkan suplai PLTS dan PLN.

Fitur yang tersedia:

- Monitoring daya masuk dari PLTS Atap Lantai 4.
- Visualisasi suplai cadangan dari jaringan PLN.
- Pemantauan total konsumsi energi gedung.
- Perhitungan kondisi defisit dan surplus energi (*net energy*).
- Grafik arus dan tegangan menggunakan Chart.js.
- Simulasi iradiasi matahari melalui slider (80–1050 W/m²).
- Simulasi tegangan listrik melalui slider (205–235 V).
- Integrasi data cuaca dan iradiasi matahari Kota Bogor melalui Open-Meteo API.

### 3. Manajemen Ruangan (14 Ruangan, 4 Lantai)

Sistem pengelolaan dan pemantauan konsumsi energi berdasarkan ruangan dan jadwal operasional.

Fitur yang tersedia:

- Filter ruangan berdasarkan lantai (Lantai 1–4).
- Filter berdasarkan shift (Pagi, Siang, Malam, dan Kosong).
- Monitoring status okupansi dan jadwal penggunaan ruangan.
- Simulasi kendali beban otomatis.
- Pemutusan beban pada ruangan kosong di luar jadwal operasional sebagai skenario penghematan energi.
- Monitoring konsumsi daya lampu (Watt) dan AC (Watt) setiap ruangan.

### 4. Keamanan dan Proteksi Suhu

Sistem pemantauan suhu panel listrik dan inverter PLTS untuk mendukung pencegahan kondisi panas berlebih.

| Parameter | Ambang Batas | Tindakan Sistem |
| --- | --- | --- |
| Peringatan Dini | > 45 °C | Simulasi notifikasi WhatsApp |
| Kondisi Bahaya | ≥ 50 °C | Simulasi trip proteksi dan pemutusan beban |

Fitur yang tersedia:

- Monitoring suhu panel dan inverter PLTS.
- Peringatan dini ketika suhu melampaui ambang batas.
- Simulasi pemutusan beban melalui mekanisme proteksi kontaktor.

### 5. Analisis Dampak dan Estimasi Biaya

Modul analisis untuk mengevaluasi efisiensi penggunaan energi serta dampak penerapan sistem terhadap biaya operasional.

Fitur yang tersedia:

- Kalkulasi konsumsi energi listrik (kWh).
- Estimasi biaya penggunaan listrik.
- Estimasi pengurangan emisi CO₂.
- Pemodelan kontribusi suplai PLTS terhadap kebutuhan energi gedung.
- Tabel perbandingan dampak berdasarkan skenario penggunaan energi.

### 6. Sistem Penunjang Keputusan (SPK)

Modul rekomendasi untuk membantu pengambilan keputusan terkait pengelolaan dan optimalisasi sistem energi.

Fitur yang tersedia:

- Rekomendasi berdasarkan kondisi sistem.
- Usulan penyetelan perangkat (*device tuning*).
- Rekomendasi penambahan perangkat keras (*hardware add*).
- Alur persetujuan berjenjang:
  - Sarana dan Prasarana.
  - Pimpinan Kampus.
  - Super Admin / Pengadaan.
- Riwayat pengiriman dan simulasi notifikasi WhatsApp Gateway.

### 7. Administrasi dan Manajemen Pengguna

Modul administrasi untuk mengelola informasi kampus, akun pengguna, dan pelaporan sistem.

Fitur yang tersedia:

- Pengelolaan pengumuman kampus.
- Penambahan dan penghapusan akun pengelola.
- Ekspor laporan berdasarkan *role* ke format Excel (`.xlsx`) menggunakan SheetJS.
- Sinkronisasi *state* aplikasi ke Firebase Realtime Database dengan interval 5 detik.

---

## Role dan Hak Akses

Sistem menerapkan pembagian hak akses berdasarkan peran pengguna (*role-based access*).

| Role | Hak Akses |
| --- | --- |
| **Publik (Dosen/Mahasiswa)** | Melihat portal publik, pengumuman, dan status energi. |
| **Teknisi Sarpras** | Mengendalikan ruangan, mengubah parameter iradiasi, tegangan, dan suhu, menerima peringatan, serta mengajukan SPK. |
| **Pimpinan Kampus** | Menyetujui atau melakukan eskalasi terhadap usulan SPK. |
| **Super Admin** | Memiliki seluruh hak akses, termasuk manajemen pengguna dan pengumuman. |

---

## Akun Demo

Berikut akun yang tersedia untuk kebutuhan pengujian purwarupa.

| Role | Email | Password |
| --- | --- | --- |
| **Super Admin** | `admin@ubsi.ac.id` | `admin123` |
| **Teknisi Sarpras** | `sarpras@ubsi.ac.id` | `sarpras123` |
| **Pimpinan Kampus** | `pimpinan@ubsi.ac.id` | `pimpinan123` |

> **Security Notice:** Akun di atas merupakan akun demonstrasi. Kredensial masih ditanam langsung di dalam `index.html` sehingga tidak aman untuk penggunaan produksi. Seluruh kredensial wajib diganti dan mekanisme autentikasi perlu diperkuat sebelum sistem digunakan secara publik atau diserahkan kepada institusi.

---

## Tech Stack

Teknologi yang digunakan dalam pengembangan purwarupa SI-ENERGI meliputi:

| Komponen | Teknologi |
| --- | --- |
| **Frontend** | HTML5, CSS3, Vanilla JavaScript |
| **Visualisasi Grafik** | Chart.js 4.x melalui CDN |
| **Ekspor Excel** | SheetJS (`xlsx@0.18.5`) melalui CDN |
| **Data Cuaca dan Iradiasi** | Open-Meteo API |
| **Database (Opsional)** | Firebase Realtime Database |
| **Deployment** | Netlify Static Hosting |
| **Build Tool** | Tidak menggunakan build tool maupun framework |

---

## Struktur Repository

Struktur repository dirancang sederhana agar mudah dipahami dan dijalankan.

```text
si-energi/
├── index.html      # Aplikasi utama (HTML, CSS, dan JavaScript)
└── README.md       # Dokumentasi proyek

Dokumen pendukung berupa karya tulis ilmiah, presentasi, dan lampiran dapat diakses melalui:

[Google Drive — Dokumen Lengkap SI-ENERGI](https://drive.google.com/drive/folders/1mtQTwQCtNViJ6gDUFC0sM-hQXZc3zjdM)

---

## Cara Menjalankan Aplikasi

Terdapat tiga metode untuk menjalankan purwarupa SI-ENERGI.

### Metode 1 — Membuka Langsung di Browser

Metode paling sederhana tanpa instalasi dependensi.

1. Download atau clone repository.
2. Buka file `index.html` menggunakan browser seperti Google Chrome atau Microsoft Edge.
3. Aplikasi dapat langsung digunakan.

### Metode 2 — Menggunakan Live Server

Metode ini direkomendasikan untuk pengembangan lokal.

1. Clone repository:

```bash
git clone [https://github.com/alfntnico/si-energi.git](https://github.com/alfntnico/si-energi.git)
cd si-energi
```

2. Jalankan server lokal menggunakan salah satu perintah berikut:

Menggunakan Node.js:

```bash
npx serve .
```

Atau menggunakan Python:

```bash
python -m http.server 8000
```

3. Kemudian akses aplikasi melalui:

```text
http://localhost:8000
```

### Metode 3 — Deployment ke Netlify

Aplikasi dapat dipublikasikan melalui layanan Netlify dengan langkah berikut:

1. Login ke akun Netlify.
2. Pilih **Add New Site → Import an Existing Project**.
3. Hubungkan repository GitHub SI-ENERGI.
4. Kosongkan bagian **Build Command**.
5. Atur **Publish Directory** menjadi `.` (root repository).
6. Klik **Deploy** untuk mempublikasikan aplikasi.

---

## Konstanta dan Asumsi Perhitungan

Seluruh parameter perhitungan didefinisikan di dalam blok `<script>` pada file `index.html`.

| Parameter | Nilai | Keterangan |
| --- | --- | --- |
| `TARIF` | Rp 1.444,70/kWh | Tarif acuan estimasi biaya listrik |
| `EMISI_FAKTOR` | 0,85 | Faktor emisi CO₂ |
| `LUAS_PANEL` | 18 m² | Luas panel surya atap |
| `EFISIENSI_SISTEM` | 0,18 × 0,95 | Efisiensi panel × efisiensi sistem |
| `DURASI_OPERASIONAL` | 6 jam | Asumsi durasi operasional harian |
| `Suhu Peringatan` | > 45 °C | Peringatan dini melalui simulasi WhatsApp |
| `Suhu Bahaya` | ≥ 50 °C | Simulasi trip proteksi dan pemutusan beban |

### Konfigurasi Lokasi Open-Meteo

| Parameter | Nilai |
| --- | --- |
| **Kota** | Bogor |
| **Latitude** | `-6.5971` |
| **Longitude** | `106.8060` |
| **Timezone** | `Asia/Jakarta` |

---

## Arsitektur Sistem

Arsitektur SI-ENERGI dirancang menggunakan pendekatan integrasi perangkat keras, komunikasi data, dan aplikasi berbasis web.

### 1. Hardware Layer

Rancangan konseptual perangkat keras terdiri atas:

- **PZEM-004T:** Sensor pengukuran arus, tegangan, dan daya listrik.
- **PIR:** Sensor pendeteksi okupansi ruangan.
- **DS18B20:** Sensor pemantauan suhu.

### 2. Microcontroller Layer

- **ESP32:** Mikrokontroler yang dirancang untuk membaca data sensor dan mengirimkan informasi ke sistem backend.

### 3. Communication and Backend Layer

- **Firebase Realtime Database:** Dirancang sebagai media komunikasi dan penyimpanan data antara perangkat keras dan aplikasi.

### 4. Application Layer

- **Web Dashboard:** Antarmuka utama untuk visualisasi energi, pengelolaan ruangan, pemantauan sistem, dan pengambilan keputusan.

### 5. Notification Layer

- **WhatsApp Gateway:** Dirancang untuk mendukung pengiriman notifikasi dan peringatan sistem. Pada tahap purwarupa, mekanismenya masih berupa simulasi.

### Alur Kerja Sistem

```text
Sensor
   ↓
ESP32
   ↓
Firebase Realtime Database
   ↓
Web Dashboard
   ↓
Kendali Beban / Notifikasi WhatsApp
   ↓
Sistem Penunjang Keputusan (SPK)
```

---

## Batasan Purwarupa

Dalam tahap pengembangan saat ini, terdapat beberapa batasan implementasi yang perlu diperhatikan:

- Seluruh data yang ditampilkan merupakan data simulasi terprogram, belum berasal dari pembacaan sensor fisik secara langsung.
- Integrasi perangkat keras berupa ESP32, PZEM-004T, PIR, dan DS18B20 masih berada pada tahap rancangan konseptual dan belum diimplementasikan pada instalasi fisik kampus.
- Fitur notifikasi WhatsApp masih berupa simulasi logika dan chatbot di dalam aplikasi, belum terhubung dengan gateway pengiriman pesan sebenarnya.
- Variabel energi PLTS menggunakan asumsi energi yang tersalurkan ke beban, bukan hasil pengukuran produksi aktual panel surya.
- Implementasi fisik pada instalasi listrik 220 V memerlukan kajian kelayakan teknis, persetujuan institusi, serta pemasangan dan pengujian oleh teknisi yang kompeten dan bersertifikat.

---

## Roadmap Pengembangan

Berikut tahapan pengembangan SI-ENERGI berdasarkan status implementasinya.

### Selesai

- Pengembangan purwarupa web dashboard menggunakan HTML, CSS, dan JavaScript.
- Implementasi simulasi 14 ruangan pada 4 lantai.
- Implementasi visualisasi grafik menggunakan Chart.js.
- Implementasi simulasi Sistem Penunjang Keputusan (SPK).
- Implementasi simulasi notifikasi dan log WhatsApp.
- Fitur ekspor laporan Excel berdasarkan *role* pengguna.
- Sinkronisasi data menggunakan Firebase Realtime Database.

### Dalam Pengembangan

- Integrasi data sensor aktual melalui ESP32 dan PZEM-004T.
- Implementasi WhatsApp Gateway secara langsung.
- Pengembangan sistem autentikasi backend yang aman.
- Penggantian mekanisme login demo dengan autentikasi terintegrasi.
- Uji coba terbatas pada 1–2 ruangan di lingkungan kampus.

---

## Author

**Nico Alfianto**

Program Studi Sistem Informasi  
Universitas Bina Sarana Informatika (UBSI) — Kampus Bogor

- **Gagasan Karya Tulis Ilmiah:** SI-ENERGI (Smart Integrated Energy)
- **Kompetisi:** LKTI Ecovibes UNTAN

---

## Lisensi dan Penggunaan

Proyek SI-ENERGI dikembangkan untuk keperluan akademik, penelitian, pengembangan teknologi, dan kompetisi karya tulis ilmiah.

Proyek ini dapat digunakan sebagai referensi pembelajaran dan pengembangan dengan tetap mencantumkan kredit kepada penulis.

Copyright © Nico Alfianto. All Rights Reserved.
