# Laporan Pemetaan Sensor Ultrasonik dan Bumper

Hasil pengujian fisik dan pembacaan paket data serial *real-time* untuk korelasi nomor ID sensor, nilai bitmask bumper, orientasi sudut, dan kondisi perangkat keras.

| Parameter | Keterangan |
| :--- | :--- |
| **Identitas Robot** | `Agung_3885/Pioneer/peoplebot-sh` |
| **Koneksi Serial** | `COM12` (`9600 bps, 8N1`) |
| **Metode Pengujian** | Skrip Python (`pyserial`) pada VS Code |
| **Kondisi Uji** | `PWR` aktif, tombol `MOTORS` mati |

---

## Ringkasan Hasil Pemetaan

Pengujian dilakukan dengan menjalankan skrip Python di VS Code untuk memantau angka jarak sensor dan status bumper secara langsung. Posisi sensor dicek satu per satu dengan menghalangi piringan sensor memakai buku dari jarak dekat serta menekan tiap pelat bumper secara bergantian. Seluruh posisi dicatat dari sudut pandang tampak atas robot, dengan patokan `0°` menghadap lurus ke depan dan berputar searah jarum jam.

* **Sensor Ultrasonik (24 Kanal):** Sebanyak 15 sensor merespons halangan dengan normal (8 sensor di bawah belakang dan 7 sensor di bagian atas). Sebanyak 9 sensor lainnya tidak merespons dan angkanya tetap diam di `5000 mm` (8 sensor di bawah depan dan 1 sensor di bagian atas).
* **Pelat Bumper (10 Segmen):** Seluruh 5 pelat bumper depan dan 5 pelat bumper belakang menyala normal (10/10 aktif) dan langsung memunculkan kode HEX saat ditekan.
* **Area Kosong (*Blind Spot*):** Sensor dan bumper pada robot ini tidak melingkar penuh `360°` karena bagian tengah samping kiri dan kanan dipakai untuk roda serta tiang menara.

---

## Peta Posisi Sensor Ultrasonik

Susunan 24 sensor ultrasonik terbagi menjadi tiga baris lengkungan (masing-masing 8 sensor). Urutan nomor ID dan posisi fisik di bawah ini dicatat langsung saat pengujian dari sudut pandang tampak atas robot.

| Kelompok Ring | ID Sensor | Posisi Fisik (Tampak Atas) | Status Pembacaan |
| :--- | :--- | :--- | :--- |
| Bagian Atas | `ID 16` | Samping Kiri | Aktif |
| Bagian Atas | `ID 17` | Serong Kiri Depan | Aktif |
| Bagian Atas | `ID 18` | Kiri Depan | Aktif |
| Bagian Atas | `ID 19` | Tengah-Kiri Depan | Aktif |
| Bagian Atas | `ID 20` | Tengah-Kanan Depan | Aktif |
| Bagian Atas | `ID 21` | Kanan Depan | Aktif |
| Bagian Atas | `ID 22` | Serong Kanan Depan | **Mati (`5000 mm`)** |
| Bagian Atas | `ID 23` | Samping Kanan | Aktif |
| Bawah (Belakang) | `ID 08` | Samping Kanan | Aktif |
| Bawah (Belakang) | `ID 09` | Serong Kanan Belakang | Aktif |
| Bawah (Belakang) | `ID 10` | Kanan Belakang | Aktif |
| Bawah (Belakang) | `ID 11` | Tengah-Kanan Belakang | Aktif |
| Bawah (Belakang) | `ID 12` | Tengah-Kiri Belakang | Aktif |
| Bawah (Belakang) | `ID 13` | Kiri Belakang | Aktif |
| Bawah (Belakang) | `ID 14` | Serong Kiri Belakang | Aktif |
| Bawah (Belakang) | `ID 15` | Samping Kiri | Aktif |
| Bawah Depan | `ID 00 – 07` | Lengkungan Bawah Depan | **Mati Semua (`5000 mm`)** |

---

## Pemetaan Pelat Bumper dan Pola Bitmask HEX

Status bumper dikirim dalam 2 byte data pada paket `SIP` (`0x32`), di mana **Byte 1** mewakili bumper depan dan **Byte 2** mewakili bumper belakang. Masing-masing lengkungan memiliki 5 segmen pelat sakelar dengan nilai bit heksadesimal `02`, `04`, `08`, `10`, dan `20`.

| Kelompok Bumper | Nilai HEX | Posisi Segmen (Tampak Atas) | Status |
| :--- | :--- | :--- | :--- |
| Depan (Byte 1) | `02` | Kiri Samping-Depan | Aktif |
| Depan (Byte 1) | `04` | Serong Kiri Depan | Aktif |
| Depan (Byte 1) | `08` | Tengah Depan (pusat `0°`) | Aktif |
| Depan (Byte 1) | `10` | Serong Kanan Depan | Aktif |
| Depan (Byte 1) | `20` | Kanan Samping-Depan | Aktif |
| Belakang (Byte 2) | `02` | Kanan Samping-Belakang | Aktif |
| Belakang (Byte 2) | `04` | Serong Kanan Belakang | Aktif |
| Belakang (Byte 2) | `08` | Tengah Belakang (pusat `180°`) | Aktif |
| Belakang (Byte 2) | `10` | Serong Kiri Belakang | Aktif |
| Belakang (Byte 2) | `20` | Kiri Samping-Belakang | Aktif |

**Perilaku Penekanan Ganda (Multi-Segmen):** Ketika dua pelat bumper bersebelahan ditekan secara bersamaan (baik di bagian depan maupun belakang), robot menjumlahkan nilai bitmask heksadesimal kedua pelat tersebut:

* Pelat tengah (`08`) + pelat kanan/kiri sebelah (`04`) menghasilkan nilai **`0C`** (desimal 12).
* Pelat tengah (`08`) + pelat ujung (`02`) menghasilkan nilai **`0A`** (desimal 10).
* Pelat serong (`10`) + pelat ujung (`20`) menghasilkan nilai **`30`**, dan kombinasi dua pelat lainnya mengikuti penjumlahan bitmask serupa.

---

## Temuan Blind Spot

* **Blind Spot Samping Kanan & Kiri:** Bagian tengah sisi robot (sekitar `90°` dan `270°`) tidak memiliki sensor ultrasonik maupun pelat bumper karena area tersebut digunakan untuk roda penggerak dan tiang penyangga menara. Selain itu, karakter pancaran ultrasonik cenderung sempit dan lurus ke depan sumbu piringan sehingga tidak menjangkau celah samping tersebut.