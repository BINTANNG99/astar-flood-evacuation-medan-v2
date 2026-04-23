# Metodologi Proyek A* Evakuasi Banjir Medan
### Sistem Navigasi Rute Evakuasi Optimal Berbasis Algoritma A* dan Data SAR Sentinel-1
### Kota Medan, Sumatera Utara, Indonesia

---

## 1. Latar Belakang & Justifikasi

Kota Medan dan Kabupaten Deli Serdang merupakan wilayah yang secara konsisten mengalami banjir setiap tahun, terutama pada bulan Oktober hingga Januari. Berdasarkan penelusuran berita dan data resmi selama periode 2020–2025, ditemukan pola permasalahan yang tidak berubah dari tahun ke tahun.

Banjir semakin sering terjadi dan titik banjir tidak berkurang dari tahun ke tahun akibat pendangkalan drainase, sungai, dan kanal. Lebih dari 80% sistem drainase di Kota Medan, baik tersier, sekunder, maupun primer, dipenuhi sedimen (Jaya Arjuna, USU, 2023).

Sumatera Utara menjadi provinsi paling sering banjir di Indonesia dengan 112 kejadian sepanjang tahun 2023 (BNPB, 2023).

Pada banjir besar November 2025, sebanyak 85.591 jiwa harus mengungsi dari 514 titik banjir ke 305 lokasi evakuasi yang tersebar di 21 kecamatan (Pemko Medan, 2025).

Masalah kritis yang berulang setiap kejadian banjir besar adalah terputusnya komunikasi dan akses evakuasi. Sinyal komunikasi di Marelan dan Labuhan putus sehingga proses evakuasi dan pemberian bantuan terkendala — tim di lapangan kesulitan menjangkau warga dan menentukan rute alternatif (Wali Kota Medan Rico Waas, November 2025).

Kondisi ini menunjukkan urgensi sebuah sistem navigasi evakuasi yang dapat beroperasi secara deterministik, menghitung rute alternatif secara otomatis ketika jalan utama terblokir banjir, dan tidak bergantung sepenuhnya pada komunikasi real-time.

---

## 2. Peta Wilayah Rawan Banjir Kota Medan

Berdasarkan data berita 2020–2025 dan laporan BPBD Kota Medan, wilayah rawan banjir terbagi ke dalam lima zona:

| Zona | Kecamatan Rawan | Jenis Banjir | Penyebab Utama |
|---|---|---|---|
| Utara | Medan Marelan, Medan Labuhan, Medan Belawan | Banjir rob + luapan sungai | Pasang air laut + Sungai Belawan |
| Barat | Medan Helvetia, Medan Sunggal, Kampung Lalang | Luapan sungai | Sungai Belawan dan Babura |
| Tengah | Medan Petisah, Medan Maimun, Brigjend Katamso | Luapan sungai | Sungai Deli |
| Selatan | Medan Johor, Medan Tuntungan | Air kiriman hulu | Kiriman dari Deli Serdang/Sibolangit |
| Timur | Medan Amplas, Tembung | Genangan | Drainase buruk + curah hujan tinggi |

Tiga sungai utama yang meluap secara konsisten di setiap banjir besar adalah Sungai Deli, Sungai Babura, dan Sungai Belawan. Kecamatan yang berada di sepanjang aliran ketiga sungai ini selalu menjadi yang paling terdampak.

---

## 3. Rumusan Masalah

Bagaimana menentukan rute evakuasi optimal yang menghindari titik banjir dari lokasi korban ke posko terdekat di Kota Medan menggunakan algoritma A*, dengan data banjir berbasis simulasi historis dan data SAR Sentinel-1 secara nyata?

---

## 4. Tujuan Penelitian

1. Membangun representasi graph jaringan jalan Kota Medan dari data OpenStreetMap
2. Mensimulasikan titik-titik jalan tergenang berdasarkan data historis berita banjir 2020–2025
3. Mengintegrasikan data banjir nyata dari citra SAR Sentinel-1 periode November 2025
4. Mengimplementasikan algoritma A* dengan heuristik Haversine untuk mencari rute evakuasi optimal
5. Membandingkan hasil routing antara data simulasi manual dan data SAR nyata
6. Memvisualisasikan rute pada peta interaktif Kota Medan menggunakan Folium

---

## 5. Batasan Penelitian

- Wilayah: Kota Medan — graph jalan dari OpenStreetMap (batas administratif resmi)
- Data banjir Tahap 1: Simulasi manual berdasarkan 8 titik historis dari berita 2020–2025
- Data banjir Tahap 2: Citra SAR Sentinel-1 GRD, band VV, periode 25–30 November 2025
- Posko evakuasi: 5 titik (kantor camat, rumah sakit, masjid)
- Moda transportasi: kendaraan bermotor roda empat (network_type="drive")
- Tidak real-time — simulasi statis berdasarkan snapshot kondisi banjir

---

## 6. Dataset & Spesifikasi Teknis

### 6.1 Jaringan Jalan (OpenStreetMap)

Data jaringan jalan Kota Medan diunduh dari OpenStreetMap menggunakan library OSMnx versi 2.1.0 dengan parameter network_type="drive".

| Komponen | Nilai |
|---|---|
| Node (persimpangan jalan) | 42.678 |
| Edge (ruas jalan) | 99.720 |
| Komponen terhubung | 1 (semua node terhubung ke satu komponen) |
| Batas latitude | 3.488142 s/d 3.787459 |
| Batas longitude | 98.594767 s/d 98.745528 |
| Titik tengah | (3.608108, 98.667513) |

### 6.2 Titik Banjir Historis (Tahap 1)

| No | Lokasi | Koordinat | Sumber Berita |
|---|---|---|---|
| 1 | Kampung Lalang - Medan Sunggal | (3.5789, 98.6432) | Detik, Kompas (2022, 2025) |
| 2 | Brigjend Katamso - Medan Maimun | (3.5953, 98.6789) | Detik (2024, 2025) |
| 3 | Gaperta Ujung - Medan Helvetia | (3.5612, 98.6521) | Portal Pemko Medan (2025) |
| 4 | Jalan Pancing - Medan Tembung | (3.5701, 98.7234) | IDN Times Sumut (2025) |
| 5 | Medan Marelan - Kawasan Utara | (3.5234, 98.6678) | Portal Pemko Medan (2025) |
| 6 | Terminal Amplas - Medan Amplas | (3.6312, 98.7012) | Detik Sumut (2024) |
| 7 | Sei Mati - Medan Maimun | (3.5987, 98.6812) | Kompas (2022) |
| 8 | Tanjung Mulia - Medan Deli | (3.5478, 98.7123) | Mistar.id (2025) |

### 6.3 Posko Evakuasi

| No | Nama Posko | Koordinat | Tipe |
|---|---|---|---|
| 1 | Kantor Camat Medan Helvetia | (3.5598, 98.6489) | Kantor camat |
| 2 | RSU Adam Malik | (3.5667, 98.6789) | Rumah sakit |
| 3 | Kantor Camat Medan Sunggal | (3.5812, 98.6401) | Kantor camat |
| 4 | Masjid Raya Al-Mashun | (3.5756, 98.6803) | Rumah ibadah |
| 5 | Kantor Camat Medan Maimun | (3.5934, 98.6756) | Kantor camat |

### 6.4 Data SAR Sentinel-1 (Tahap 2)

| Parameter | Nilai |
|---|---|
| Sumber | Google Earth Engine — COPERNICUS/S1_GRD |
| Periode | 25–30 November 2025 |
| Band | VV (Vertical-Vertical polarization) |
| Jumlah citra | 3 scene |
| Threshold deteksi air | VV < -15 dB (standar literatur flood mapping SAR) |
| Agregasi | Median dari 3 scene |
| Sampling scale | 50 meter per piksel |
| Jumlah titik sampel | 126 titik tergenang |
| Total area tergenang | 46.26 km2 |

---

## 7. Metodologi Teknis

### 7.1 Tahap 1 — Simulasi Manual

```
LANGKAH 1: Persiapan Data
  - Download graph jalan Medan via OSMnx (42.678 node, 99.720 edge)
  - Koreksi koordinat: Medan berada di belahan bumi utara (latitude positif)
  - Snap koordinat manual ke node terdekat via ox.distance.nearest_nodes()

LANGKAH 2: Pemodelan Zona Banjir
  - Zona banjir = radius 300 meter dari titik historis
  - Edge terblokir = hanya edge dimana KEDUA ujung node berada dalam zona banjir
    (edge yang mengarah keluar zona tetap terbuka sebagai jalur evakuasi)
  - Skenario A: 3 titik aktif -> 148 node tergenang, 302 edge terblokir
  - Skenario B: 5 titik aktif -> 268 node tergenang, 529 edge terblokir
  - Skenario C: 8 titik aktif -> 393 node tergenang, 775 edge terblokir

LANGKAH 3: Penanganan Titik Terkepung (BFS Zone-Exit)
  - Jika node start berada dalam zona banjir dan semua edge keluarnya terblokir
  - Jalankan BFS dari node start
  - Temukan node pertama di tepi zona yang memiliki edge keluar bebas
  - Gunakan node tersebut sebagai titik keberangkatan A*

LANGKAH 4: Implementasi A*
  - Heuristik: Haversine distance
  - f(n) = g(n) + h(n)
    g(n) = total jarak aktual dari titik start dalam meter
    h(n) = estimasi Haversine ke posko tujuan dalam meter
  - A* dicoba ke semua 5 posko, pilih jarak terpendek
```

### 7.2 Tahap 2 — Integrasi SAR Sentinel-1

```
LANGKAH 1: Akses Data SAR via Google Earth Engine
  - Filter koleksi COPERNICUS/S1_GRD berdasarkan:
    batas wilayah Medan, periode 25-30 November 2025,
    mode IW, polarisasi VV

LANGKAH 2: Deteksi Area Tergenang
  - Agregasi 3 citra dengan median
  - Threshold: VV < -15 dB = tergenang
  - Total area tergenang: 46.26 km2

LANGKAH 3: Sampling Koordinat Tergenang
  - Sample 126 titik dari piksel tergenang (scale=50m)
  - Ekstrak koordinat lat/lon setiap titik

LANGKAH 4: Konversi ke Blocked Edges
  - Radius zona per titik SAR: 500 meter
  - Hasil: 522 node tergenang, 1.204 edge terblokir

LANGKAH 5: Jalankan A* dengan Data SAR
  - Proses identik dengan Tahap 1
  - BFS zone-exit + A* ke posko terdekat
```

---

## 8. Hasil Simulasi

### 8.1 Skenario A — Banjir Ringan (3 titik aktif)

| Lokasi Banjir | Posko Tujuan | Jarak |
|---|---|---|
| Kampung Lalang - Medan Sunggal* | Kantor Camat Medan Sunggal | 0.80 km |
| Brigjend Katamso - Medan Maimun | Terkepung total | - |
| Gaperta Ujung - Medan Helvetia* | Kantor Camat Medan Helvetia | 1.20 km |
| Jalan Pancing - Medan Tembung | Masjid Raya Al-Mashun | 5.52 km |
| Medan Marelan - Kawasan Utara | Kantor Camat Medan Helvetia | 7.12 km |
| Terminal Amplas - Medan Amplas | Masjid Raya Al-Mashun | 9.03 km |
| Sei Mati - Medan Maimun | Masjid Raya Al-Mashun | 3.92 km |
| Tanjung Mulia - Medan Deli | Masjid Raya Al-Mashun | 5.97 km |

*keluar zona dulu via BFS | Berhasil: 7/8 | Rata-rata: 4.79 km

### 8.2 Skenario B — Banjir Sedang (5 titik aktif)

| Lokasi Banjir | Posko Tujuan | Jarak |
|---|---|---|
| Kampung Lalang - Medan Sunggal* | Kantor Camat Medan Sunggal | 0.80 km |
| Brigjend Katamso - Medan Maimun | Terkepung total | - |
| Gaperta Ujung - Medan Helvetia* | Kantor Camat Medan Helvetia | 1.20 km |
| Jalan Pancing - Medan Tembung* | Masjid Raya Al-Mashun | 5.47 km |
| Medan Marelan - Kawasan Utara* | Kantor Camat Medan Helvetia | 7.21 km |
| Terminal Amplas - Medan Amplas | Masjid Raya Al-Mashun | 9.03 km |
| Sei Mati - Medan Maimun | Masjid Raya Al-Mashun | 3.92 km |
| Tanjung Mulia - Medan Deli | Masjid Raya Al-Mashun | 5.97 km |

Berhasil: 7/8 | Rata-rata: 4.80 km

### 8.3 Skenario C — Banjir Parah (8 titik aktif)

| Lokasi Banjir | Posko Tujuan | Jarak |
|---|---|---|
| Kampung Lalang - Medan Sunggal* | Kantor Camat Medan Sunggal | 0.80 km |
| Brigjend Katamso - Medan Maimun | Terkepung total | - |
| Gaperta Ujung - Medan Helvetia* | Kantor Camat Medan Helvetia | 1.20 km |
| Jalan Pancing - Medan Tembung* | Masjid Raya Al-Mashun | 5.47 km |
| Medan Marelan - Kawasan Utara* | Kantor Camat Medan Helvetia | 7.21 km |
| Terminal Amplas - Medan Amplas | Masjid Raya Al-Mashun | 9.03 km |
| Sei Mati - Medan Maimun* | Masjid Raya Al-Mashun | 5.71 km |
| Tanjung Mulia - Medan Deli* | Masjid Raya Al-Mashun | 5.86 km |

Berhasil: 7/8 | Rata-rata: 5.04 km

### 8.4 SAR Sentinel-1 — Banjir Nyata November 2025

| Lokasi Banjir | Posko Tujuan | Jarak |
|---|---|---|
| Kampung Lalang - Medan Sunggal* | Kantor Camat Medan Sunggal | 0.53 km |
| Brigjend Katamso - Medan Maimun* | Kantor Camat Medan Maimun | 1.94 km |
| Gaperta Ujung - Medan Helvetia* | Kantor Camat Medan Helvetia | 0.72 km |
| Jalan Pancing - Medan Tembung | Masjid Raya Al-Mashun | 5.52 km |
| Medan Marelan - Kawasan Utara | Kantor Camat Medan Helvetia | 7.12 km |
| Terminal Amplas - Medan Amplas | Kantor Camat Medan Maimun | 8.31 km |
| Sei Mati - Medan Maimun | Kantor Camat Medan Maimun | 2.37 km |
| Tanjung Mulia - Medan Deli | Masjid Raya Al-Mashun | 5.97 km |

Berhasil: 8/8 | Rata-rata: 4.06 km

---

## 9. Perbandingan Manual vs SAR

| Metrik | Manual Skenario C | SAR Sentinel-1 |
|---|---|---|
| Rute berhasil | 7/8 (87.5%) | 8/8 (100%) |
| Rata-rata jarak | 5.04 km | 4.06 km |
| Node tergenang | 393 | 522 |
| Edge terblokir | 775 | 1.204 |
| Brigjend Katamso | Terkepung total | Berhasil (1.94 km) |

---

## 10. Analisis & Temuan

1. Masjid Raya Al-Mashun menjadi posko yang paling sering dituju di semua skenario manual karena lokasinya strategis di pusat kota.

2. Brigjend Katamso terkepung total di semua skenario manual karena berada tepat di kawasan luapan Sungai Deli yang paling parah. Data SAR yang lebih akurat menggambarkan batas zona banjir secara presisi sehingga rute ke Kantor Camat Medan Maimun (1.94 km) berhasil ditemukan.

3. Lima dari 8 titik banjir memerlukan mekanisme BFS zone-exit sebelum A* dapat dijalankan, mencerminkan kondisi nyata di lapangan — korban perlu evakuasi awal sebelum bisa menggunakan kendaraan.

4. Rata-rata jarak meningkat dari Skenario A (4.79 km) ke Skenario C (5.04 km) — semakin parah banjir, rute yang tersedia semakin panjang karena jalan terdekat terblokir.

5. Data SAR menghasilkan rata-rata jarak lebih pendek (4.06 km) karena batas zona tergenang lebih presisi dibanding simulasi manual dengan radius seragam 300 meter.

6. Terminal Amplas konsisten memiliki jarak terjauh di semua kondisi karena lokasinya di ujung selatan Medan, jauh dari semua posko yang didefinisikan.

---

## 11. Kesimpulan

Algoritma A* dengan heuristik Haversine berhasil menemukan rute evakuasi optimal untuk 7/8 titik pada simulasi manual dan 8/8 titik pada data SAR nyata. Integrasi data SAR Sentinel-1 terbukti meningkatkan akurasi deteksi zona banjir dan kualitas routing secara signifikan.

Kawasan Brigjend Katamso - Medan Maimun memerlukan penambahan posko evakuasi atau moda evakuasi non-kendaraan mengingat lokasinya yang secara konsisten berada di pusat zona banjir terparah.

---

## 12. Tools & Library

| Library | Versi | Fungsi |
|---|---|---|
| Python | 3.x | Bahasa pemrograman utama |
| OSMnx | 2.1.0 | Download dan pemrosesan graph jalan |
| NetworkX | 3.6.1 | Implementasi algoritma A* |
| Folium | latest | Visualisasi peta interaktif |
| Google Earth Engine | latest | Akses data Sentinel-1 SAR |
| geemap | latest | Jembatan GEE ke Python |
| NumPy | latest | Komputasi numerik |

---

## 13. Referensi

- Hart, P.E., Nilsson, N.J., Raphael, B. (1968). A Formal Basis for the Heuristic Determination of Minimum Cost Paths. IEEE Transactions on Systems Science and Cybernetics, 4(2), 100-107.
- Boeing, G. (2017). OSMnx: New Methods for Acquiring, Constructing, Analyzing Urban Street Networks. Computers, Environment and Urban Systems, 65, 126-139.
- BNPB Indonesia (2023). Data Kejadian Bencana Banjir Nasional 2023.
- Portal resmi Pemko Medan (2025). Banjir Medan: 85.591 Warga Mengungsi di 305 Lokasi.
- Detik Sumut (2024). Banjir Parah di Medan saat Pilkada 2024.
- Kompas (2023). Banjir yang Telah Menjadi Langganan di Medan.
- Copernicus/ESA. Sentinel-1 SAR GRD Product Specification.
- BPBD Kota Medan (2020). Grafik Data Bencana Kota Medan 2020.
