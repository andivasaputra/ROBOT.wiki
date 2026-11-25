# Protokol Komunikasi Serial untuk Pembacaan Sensor

Dokumentasi hasil pengujian awal komunikasi serial dan respons sensor pada robot **PeopleBot (`Agung_3885 / Pioneer / peoplebot-sh`)** menggunakan perangkat lunak **XCTU**.

---

## 1. Pengaturan Uji di XCTU

* **Port & Baudrate:** `COM12` (`9600 bps`, `8N1`)
* **Kondisi Robot:** Daya utama (`PWR`) aktif, tombol `MOTORS` dalam keadaan mati agar robot tetap diam di tempat selama pengujian.

---

## 2. Paket Perintah HEX yang Berhasil Diuji Berurutan

| Urutan | Nama Paket | Frame Perintah (HEX) | Respons Robot & Keterangan |
| :--- | :--- | :--- | :--- |
| 1 | `1_SYNC0` | `FA FB 03 00 00 00` | Dibalas *echo* oleh robot |
| 2 | `2_SYNC1` | `FA FB 03 01 00 01` | Dibalas *echo* oleh robot |
| 3 | `3_SYNC2` | `FA FB 03 02 00 02` | Robot berbunyi bip dan membalas identitas (`Agung_3885 / Pioneer / peoplebot-sh`) |
| 4 | `4_OPEN` | `FA FB 03 01 00 01` | Sesi terbuka dan robot mulai mengirim deretan data HEX secara terus-menerus |
| 5 | `5_SONAR_ON` | `FA FB 06 1C 3B 01 00 1D 3B` | Mengaktifkan sensor ultrasonik |
| 6 | `6_CLOSE` | `FA FB 03 02 00 02` | Menutup sesi dan menghentikan aliran data dari robot |
| 7 | `7_SONAR_OFF` | `FA FB 06 1C 3B 00 00 1C 3B` | Mematikan sensor ultrasonik (aliran data rutin tetap berjalan sampai sesi ditutup) |
| 8 | `8_CONFIG` | `FA FB 03 12 00 12` | Memunculkan balasan paket konfigurasi dan identitas robot di tengah aliran data |
| — | *Respon Error* | `FA FB 03 FF 00 FF` | Muncul jika urutan *handshake* salah atau dikirim berulang |

---

## 3. Hasil Pengamatan Sensor dan Dokumentasi

* **Pengamatan Fisik Langsung:**
  * Saat `4_OPEN` dikirim, terdengar suara halus seperti *gear* berputar dari bodi robot (detak sensor ultrasonik bekerja).
  * Tidak ada perubahan suara saat `5_SONAR_ON` dikirim, dan suara tersebut langsung hilang ketika `7_SONAR_OFF` dikirim.
  * Pengujian dilakukan dengan menggerakkan tangan di depan sensor ultrasonik bagian atas dan bawah, serta menekan pelat bumper depan-belakang dari kanan ke kiri sambil merekam layar *Console log* XCTU.

* **Hasil Pembacaan Log HEX (Dengan Bantuan AI):**
  * *Catatan: Pembacaan struktur paket log di bawah ini dibantu menggunakan AI karena penulis belum memahami cara membaca deretan log HEX secara langsung.*
  * **Paket Rutin SIP (`0x32`):** Tegangan baterai terbaca pada nilai `89` hex (`13,7 V`), nilai jarak sensor ultrasonik berubah dari kondisi kosong `88 13` (`5.000 mm`) saat tangan digerakkan, dan 2 byte status bumper berubah dari `00 00` saat pelat bumper ditekan.
  * **Paket Konfigurasi (`0x20` dari `8_CONFIG`):** Memuat identitas robot `Agung_3885`, versi firmware `ARCOS 3.0`, interval pengiriman data `100 ms`, serta batas kecepatan translasi `1.500 mm/s`.