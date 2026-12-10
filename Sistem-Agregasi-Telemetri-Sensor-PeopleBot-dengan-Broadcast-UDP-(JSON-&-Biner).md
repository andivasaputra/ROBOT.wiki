# Sistem Agregasi Telemetri Sensor PeopleBot dengan Broadcast UDP (JSON & Biner)

**Agregasi Data Telemetri Sensor dan Transmisi Antar-Modul via UDP**

> **Ringkasan Capaian:** Seluruh aliran data sensor dari koneksi serial robot (24 kanal sonar, 10 segmen bumper depan/belakang, odometri, dan tegangan baterai) telah berhasil disatukan ke dalam satu objek data terstandar (`UnifiedSensorPacket`) dan diuji pengirimannya ke aplikasi lain melalui protokol UDP localhost pada mode **JSON (284 byte)** maupun **Biner (81 byte)**.

---

## 1. Latar Belakang & Tujuan

Sesuai arahan untuk memulai pengolahan sensor secara bertahap sebelum integrasi kamera, tahap ini berfokus pada penyatuan data mentah dari berbagai sensor PeopleBot menjadi satu kesatuan paket data yang konsisten. Tujuannya agar modul lain (seperti kontrol motor, navigasi, atau sistem pemantauan) dapat membaca seluruh status robot secara efisien tanpa perlu mengakses koneksi serial secara langsung.

---

## 2. Arsitektur Aliran Data

Sistem dibangun menggunakan Python dengan pemisahan antara pembacaan serial dan pengiriman jaringan menggunakan antrean data (`queue.Queue`) serta *background thread* agar komunikasi serial tetap responsif dan tidak terhambat proses jaringan.

```text
Watchdog_PeopleBot.py (COM6) -> SensorAggregator (UnifiedSensorPacket) -> UdpBroadcaster (127.0.0.1:5005) -> Modul Penerima (test_listener.py)
```

---

## 3. Struktur File Proyek

* **`Watchdog_PeopleBot.py`** — Modul pembaca komunikasi serial ARCOS dari port `COM6`.
* **`Sensor_Aggregator.py`** — Agregator utama yang menyatukan seluruh data sensor ke dalam `UnifiedSensorPacket` dan menyiarkannya secara asinkron lewat UDP.
* **`test_listener.py`** — Skrip penerima (*listener*) untuk menguji pengiriman paket UDP, mendekode format JSON maupun biner, serta memantau nilai sensor secara langsung.

---

## 4. Struktur Paket Data Terpadu (`UnifiedSensorPacket`)

Setiap kali paket SIP diterima dari `Watchdog_PeopleBot.py`, kelas `SensorAggregator` melakukan normalisasi data dan mengemasnya ke dalam struktur `UnifiedSensorPacket` dengan rincian komponen berikut:

| Field / Komponen | Tipe & Satuan | Keterangan & Pemrosesan |
| :--- | :--- | :--- |
| `seq` & `timestamp` | Integer & Float (detik) | Nomor urut paket inkremental dan waktu pengambilan data (*epoch*) untuk melacak kontinuitas paket. |
| `sonar_mm` | List 24 Integer (mm) | Pembacaan jarak dari seluruh 24 kanal sensor sonar depan dan belakang secara berurutan (indeks `0–23`). |
| `sonar_healthy` | List 24 Boolean | Status kesehatan tiap kanal sonar. Secara otomatis menandai kanal nonaktif (termasuk sonar ID 22 yang terdeteksi mati di perangkat keras). |
| `bumper_front` & `bumper_rear` | List 5 Boolean (masing-masing) | Hasil *decode* bitmask (`0x02` hingga `0x20`) untuk 5 segmen bumper depan dan 5 segmen bumper belakang. |
| `odom` | 3 Float (`x`, `y`, $\theta$ deg) | Posisi odometri X, Y, dan orientasi sudut hadap robot (dalam derajat) dari *encoder* roda. |
| `voltage_v` | Float (Volt) | Tegangan baterai utama robot untuk pemantauan daya (terbaca stabil di kisaran `13,60 V` saat pengujian). |

---

## 5. Perbandingan Efisiensi Format Transmisi UDP

Untuk mendukung fleksibilitas integrasi antar-modul, pengirim UDP menyediakan dua opsi serialisasi pada alamat `127.0.0.1:5005` yang telah diuji langsung menggunakan skrip penerima terpisah (`test_listener.py`):

| Mode Format | Ukuran Paket | Struktur Pengemasan | Kegunaan Utama |
| :--- | :--- | :--- | :--- |
| **JSON Ringkas** (`UDP_FORMAT="json"`) | **284 byte** | Teks UTF-8 tanpa spasi berlebih (*compact separators*). | Sangat mudah dibaca langsung untuk *debugging* dan integrasi cepat lintas bahasa pemrograman. |
| **Biner Struct** (`UDP_FORMAT="binary"`) | **81 byte** | 2 byte *header* `PB` + 79 byte biner (`<dIBBB24H3ff`). | Hemat **~71%** ukuran data dibanding JSON; optimal untuk komunikasi *real-time* berfrekuensi tinggi. |

---

## 6. Cara Menjalankan & Hasil Pengujian

1. **Langkah Pengujian Multi-Terminal:**
   Jalankan `test_listener.py` di terminal pertama, lalu jalankan `Sensor_Aggregator.py` di terminal kedua (pastikan port `COM6` tersedia). Format diubah melalui pengaturan `UDP_FORMAT` (`"json"` atau `"binary"`).

   ```powershell
   # Terminal 1
   .\.venv\Scripts\python.exe .\test_listener.py

   # Terminal 2
   .\.venv\Scripts\python.exe .\Sensor_Aggregator.py
   ```

2. **Validasi Koneksi & Pengiriman:**
   Pengujian multi-terminal menunjukkan paket data mengalir stabil dari `Sensor_Aggregator.py` ke `test_listener.py` tanpa kehilangan urutan (`seq` berurutan hingga ratusan paket pada kedua mode format).

3. **Stabilitas Proses:**
   Penambahan batas waktu baca (*socket timeout*) dan penutupan port serial yang aman memastikan kedua proses dapat dihentikan secara bersih melalui `Ctrl+C` di lingkungan Windows.

---

**Status:** Modul penggabung dan pengirim data sensor telah selesai untuk tahap ini.