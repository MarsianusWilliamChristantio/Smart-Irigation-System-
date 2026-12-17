# 🌱 Sistem Penyiraman Otomatis dengan AI Decision Tree

Sistem penyiraman tanaman otomatis berbasis Arduino dengan Decision Tree AI untuk prediksi durasi penyiraman optimal berdasarkan kondisi lingkungan.

![Version](https://img.shields.io/badge/version-2.0-blue)
![Arduino](https://img.shields.io/badge/Arduino-Uno%2FNano-00979D)
![AI](https://img.shields.io/badge/AI-Decision%20Tree-orange)

---

## 📋 Daftar Isi

- [Fitur](#-fitur)
- [Hardware](#-hardware)
- [Wiring Diagram](#-wiring-diagram)
- [Library](#-library-yang-diperlukan)
- [Instalasi](#-instalasi)
- [Konfigurasi](#-konfigurasi)
- [Cara Kerja AI](#-cara-kerja-ai)
- [Perintah Bluetooth](#-perintah-bluetooth)
- [Troubleshooting](#-troubleshooting)

---

## ✨ Fitur

### 🤖 Decision Tree AI
- Prediksi durasi penyiraman: **0 detik**, **5 detik**, atau **12 detik**
- Berdasarkan 4 parameter lingkungan:
  - 💧 Kelembapan tanah (%)
  - 🌡️ Suhu udara (°C)
  - 💨 Kelembapan udara / RH (%)
  - ☀️ Intensitas cahaya (lux)

### 🛡️ Fault Detection
- Monitoring efektivitas penyiraman
- 3-strike system: sistem otomatis masuk mode gangguan jika 3x penyiraman tidak efektif
- Deteksi masalah: air habis, pompa rusak, selang tersumbat, sensor rusak

### ⏱️ Periode Penyerapan
- Tunggu **10 menit** setelah penyiraman
- Cek apakah kelembapan tanah naik >= 3%
- Reset counter jika efektif, increment jika tidak

### 📱 Kontrol Bluetooth
- Monitoring real-time via smartphone (iOS/Android)
- Override manual untuk testing
- Status lengkap semua sensor

### 🔧 Toleransi Kesalahan
- Sistem tetap bekerja walau sensor I2C gagal
- Fallback ke nilai default
- Warning notification untuk troubleshooting

---

## 🛠️ Hardware

### Board & Komponen Utama
| Komponen | Spesifikasi | Keterangan |
|----------|-------------|------------|
| Microcontroller | Arduino Uno R3 / Nano | 5V, ATmega328P |
| Sensor Tanah | Capacitive/Resistive Soil Moisture | Analog output |
| Relay | 1-Channel 5V | Active LOW recommended |
| Pompa Air | DC 3-12V | Dengan catu daya terpisah |
| Bluetooth | HC-08 (BLE 4.0) | Support iOS & Android |

### Sensor I2C (Opsional - Untuk AI)
| Sensor | Fungsi | Alamat I2C |
|--------|--------|------------|
| **AHT20** | Suhu & Kelembapan Udara | 0x38 |
| **BMP280** | Tekanan Udara | 0x76 / 0x77 |
| **BH1750** | Intensitas Cahaya | 0x23 |

> ⚠️ **Catatan:** Sensor I2C bersifat opsional. Sistem tetap berjalan dengan nilai default jika sensor tidak terpasang.

### Komponen Tambahan
- Resistor 1kΩ dan 2kΩ (pembagi tegangan untuk Bluetooth)
- Dioda 1N4007 (flyback protection untuk pompa)
- Kabel jumper
- Breadboard / PCB
- Catu daya untuk pompa (baterai/adapter)

---

## 🔌 Wiring Diagram

### Pin Mapping Arduino Uno/Nano

#### Sensor & Aktuator
| Komponen | Pin Arduino | Keterangan |
|----------|-------------|------------|
| Soil Moisture VCC | D7 | Power control (anti-korosi) |
| Soil Moisture GND | GND | Ground |
| Soil Moisture AOUT | A0 | Analog output |
| Relay VCC | 5V | Power relay module |
| Relay GND | GND | Ground |
| Relay IN | D8 | Control signal |
| LED Indicator | D13 | Built-in LED |

#### Bluetooth HC-08
| HC-08 | Arduino | Keterangan |
|-------|---------|------------|
| VCC | 5V | Power |
| GND | GND | Ground |
| TXD | D2 | Ke RX Arduino (langsung) |
| RXD | D3 | **Via pembagi tegangan 1kΩ/2kΩ** |

**Skema Pembagi Tegangan untuk RXD:**
```
D3 (5V) ----[ 1kΩ ]----+---- RXD HC-08 (3.3V)
                       |
                    [ 2kΩ ]
                       |
                      GND
```

#### Sensor I2C (AHT20, BMP280, BH1750)
| Sensor | Pin Arduino | Keterangan |
|--------|-------------|------------|
| VCC | 5V | Power (atau 3.3V) |
| GND | GND | Ground |
| SDA | A4 | I2C Data Line |
| SCL | A5 | I2C Clock Line |

> 📝 **Catatan:** Semua sensor I2C menggunakan pin SDA/SCL yang sama (A4/A5). I2C mendukung multiple devices pada satu bus.

### Wiring Diagram Visual

Lihat file `wiring_ilustrasi.svg` atau `wiring.svg` untuk diagram visual lengkap.

---

## 📚 Library Yang Diperlukan

Install via Arduino IDE → **Sketch** → **Include Library** → **Manage Libraries**

| Library | Versi Min | Fungsi |
|---------|-----------|--------|
| **Adafruit AHTX0** | 2.0.0+ | Sensor AHT20 |
| **Adafruit BMP280 Library** | 2.6.0+ | Sensor BMP280 |
| **BH1750** (by Christopher Laws) | 1.3.0+ | Sensor cahaya |
| **Wire** | Built-in | I2C communication |
| **SoftwareSerial** | Built-in | Bluetooth communication |

---

## 🚀 Instalasi

### 1. Install Library

```
Arduino IDE → Tools → Manage Libraries
Cari dan install:
- Adafruit AHTX0
- Adafruit BMP280 Library
- BH1750 (by Christopher Laws)
```

### 2. Download & Buka Project

```bash
# Clone atau download project
# Buka Arduino IDE
File → Open → Project_Penyiraman.ino
```

### 3. Konfigurasi (Opsional)

Edit nilai kalibrasi di `Project_Penyiraman.ino`:

```cpp
// Kalibrasi sensor tanah
const int ADC_KERING = 750;  // Nilai ADC saat tanah kering
const int ADC_BASAH  = 350;  // Nilai ADC saat tanah basah

// Relay configuration
const bool RELAY_ACTIVE_LOW = true;  // Ubah jika relay active HIGH

// Mode kalibrasi (untuk debugging)
const bool MODE_KALIBRASI = false;  // Set true untuk kalibrasi
```

### 4. Upload ke Arduino

```
1. Tools → Board → Arduino Uno (atau Nano)
2. Tools → Port → Pilih port Arduino Anda
3. Sketch → Verify/Compile
4. Sketch → Upload
```

### 5. Test

```
Tools → Serial Monitor
Baud rate: 9600
Kirim 'S' untuk status lengkap
```

---

## ⚙️ Konfigurasi

### Kalibrasi Sensor Tanah

**Langkah 1: Aktifkan Mode Kalibrasi**
```cpp
const bool MODE_KALIBRASI = true;  // Di file .ino
```

**Langkah 2: Upload & Monitor**
```
Upload → Serial Monitor (9600 baud)
Lihat nilai ADC yang ditampilkan
```

**Langkah 3: Catat Nilai ADC**
- **Probe di udara / tanah sangat kering**: Catat nilai (misal: 750)
- **Probe di air / tanah sangat basah**: Catat nilai (misal: 350)

**Langkah 4: Update Konstanta**
```cpp
const int ADC_KERING = 750;  // Nilai dari step 3
const int ADC_BASAH  = 350;  // Nilai dari step 3
```

**Langkah 5: Nonaktifkan Mode Kalibrasi**
```cpp
const bool MODE_KALIBRASI = false;
```

**Langkah 6: Upload Ulang**

### Timing Configuration

```cpp
// Timing (dalam milidetik)
const unsigned long INTERVAL_BACA  = 2000UL;    // Baca sensor tiap 2 detik
const unsigned long INTERVAL_KIRIM = 3000UL;    // Kirim ke BT tiap 3 detik
const unsigned long JEDA_RESAP     = 600000UL;  // Periode resap 10 menit
const unsigned long DURASI_MANUAL  = 30000UL;   // Pompa manual max 30 detik
```

### Fault Detection

```cpp
const uint8_t MAX_GAGAL_SIRAM = 3;              // Jumlah kegagalan max
const float MIN_KENAIKAN_KELEMBAPAN = 3.0;      // Minimal kenaikan (%)
```

---

## 🤖 Cara Kerja AI

### Decision Tree Flow

```
1. Baca Sensor (tiap 2 detik)
   ├─ Kelembapan tanah (soil moisture sensor)
   ├─ Suhu udara (AHT20 atau default 28°C)
   ├─ Kelembapan udara (AHT20 atau default 60%)
   └─ Cahaya (BH1750 atau default 10000 lux)

2. AI Prediksi (model_siram.h)
   ├─ Kelas 0 → Durasi = 0 detik (tidak perlu siram)
   ├─ Kelas 1 → Durasi = 5 detik (siram sebentar)
   └─ Kelas 2 → Durasi = 12 detik (siram lama)

3. Eksekusi
   ├─ Jika durasi >= 2 detik → Nyalakan pompa
   └─ Simpan kelembapan sebelum siram

4. Periode Resap (10 menit)
   └─ Tunggu air meresap ke tanah

5. Evaluasi Efektivitas
   ├─ Kelembapan naik >= 3% → Sukses (reset counter)
   └─ Kelembapan naik < 3% → Gagal (counter +1)

6. Fault Detection
   └─ Jika gagal 3x → Mode gangguan (cek sistem)
```

### Contoh Output Serial Monitor

```
============================================
 SISTEM PENYIRAMAN OTOMATIS - AI MODE
 Decision Tree AI
============================================
Inisialisasi sensor...
  [OK] AHT20
  [OK] BMP280
  [OK] BH1750

Interval baca   : 2 detik
Periode resap   : 10 menit
Fault detection : 3 kegagalan
Kirim ? untuk perintah.
============================================

ADC:650 Tanah:25.0% Suhu:28.5C RH:65% Lux:15234 AI:12.0s SIAGA MATI
>>> AI: Siram 12.0 detik
ADC:645 Tanah:26.2% Suhu:28.5C RH:65% Lux:15180 AI:12.0s SIRAM NYALA
ADC:640 Tanah:27.5% Suhu:28.4C RH:66% Lux:15100 AI:12.0s SIRAM NYALA
<<< Berhenti (12s), resap 10 menit
ADC:635 Tanah:28.7% Suhu:28.3C RH:66% Lux:14980 AI:5.0s RESAP MATI(resap)
...
[Resap] Naik: 8.5%
[OK] Efektif, counter reset
ADC:380 Tanah:92.5% Suhu:28.1C RH:67% Lux:14520 AI:0.0s SIAGA MATI
```

---

## 📱 Perintah Bluetooth

### Cara Koneksi
1. Buka aplikasi BLE terminal di smartphone:
   - iOS: **LightBlue**, **BLE Scanner**
   - Android: **Serial Bluetooth Terminal**, **BLE Scanner**
2. Scan device: Cari **HC-08** atau nama custom
3. Connect ke device
4. Kirim perintah (1 karakter)

### Daftar Perintah

| Perintah | Fungsi | Contoh Output |
|----------|--------|---------------|
| **S** | Status lengkap semua sensor | Tampil: ADC, Tanah, Suhu, RH, Tekanan, Lux, AI, Mode, Status, Gagal |
| **N** | Nyalakan pompa manual (30 detik) | `[OK] Mode MANUAL` |
| **F** | Paksa pompa mati | `[OK] Pompa MATI` |
| **A** | Kembali ke mode AI otomatis | `[OK] Mode AI-AUTO` |
| **R** | Reset status gangguan | `[OK] Gangguan direset` |
| **K<nilai>** | Ubah ambang kering (tidak dipakai AI) | Contoh: `K750` |
| **B<nilai>** | Ubah ambang basah (tidak dipakai AI) | Contoh: `B350` |
| **?** | Bantuan | Tampil daftar perintah |

> 📝 **Catatan:** Perintah K dan B hanya untuk referensi manual, tidak digunakan oleh AI.

### Contoh Sesi Bluetooth

```
> S
============================================
SENSOR TANAH:
  ADC: 420, Kelembapan: 82.5%
SENSOR CUACA:
  Suhu: 28.5C
  RH: 65%
  Tekanan: 1013 hPa
  Cahaya: 15234 lux
KEPUTUSAN AI:
  Durasi: 0.0 detik
STATUS:
  Mode: AI-AUTO
  Status: SIAGA
  Pompa: MATI
  Gagal: 0/3
============================================

> N
[OK] Mode MANUAL

> A
[OK] Mode AI-AUTO
```

---

## 🐛 Troubleshooting

### Sensor I2C Tidak Terdeteksi

**Gejala:**
```
[WARN] AHT20 tidak terdeteksi
[WARN] BMP280 tidak terdeteksi
[WARN] BH1750 tidak terdeteksi
```

**Solusi:**
1. ✅ Cek koneksi SDA/SCL (A4/A5)
2. ✅ Cek VCC dan GND sensor
3. ✅ Gunakan I2C scanner untuk cek alamat
4. ✅ BMP280: coba alamat 0x76 atau 0x77
5. ℹ️ Sistem tetap jalan dengan nilai default

**I2C Scanner Code:**
```cpp
// Upload code ini untuk scan alamat I2C
#include <Wire.h>
void setup() {
  Serial.begin(9600);
  Wire.begin();
  Serial.println("Scanning I2C...");
  for(byte i = 1; i < 127; i++) {
    Wire.beginTransmission(i);
    if (Wire.endTransmission() == 0) {
      Serial.print("Found: 0x");
      Serial.println(i, HEX);
    }
  }
}
void loop() {}
```

### Pompa Tidak Menyala

**Gejala:** LED D13 menyala tapi pompa tidak bekerja

**Solusi:**
1. ✅ Cek `MODE_KALIBRASI = false`
2. ✅ Cek koneksi relay (D8)
3. ✅ Cek `RELAY_ACTIVE_LOW`:
   - Relay nyala saat signal LOW → `true`
   - Relay nyala saat signal HIGH → `false`
4. ✅ Cek catu daya pompa (terpisah dari Arduino)
5. ✅ Test manual dengan perintah `N`

### Pompa Nyala Terus Sejak Boot

**Gejala:** Pompa nyala saat Arduino dinyalakan

**Solusi:**
```cpp
// Ubah setting relay
const bool RELAY_ACTIVE_LOW = false;  // Ganti true → false
```

### Bluetooth Tidak Connect

**Gejala:** Smartphone tidak bisa connect ke HC-08

**Solusi:**
1. ✅ Cek baud rate: **9600**
2. ✅ Cek pembagi tegangan di RXD (1kΩ/2kΩ)
3. ✅ Cek koneksi:
   - TXD HC-08 → D2 (langsung)
   - RXD HC-08 → D3 (via pembagi tegangan)
4. ✅ iOS: Gunakan app **LightBlue** atau **BLE Scanner**
5. ℹ️ HC-08 tidak muncul di Settings > Bluetooth (normal untuk BLE)

### Mode Gangguan Terus Menerus

**Gejala:**
```
*** MODE GANGGUAN ***
Cek: air/pompa/selang/sensor
```

**Solusi:**
1. ✅ Cek air dalam tangki (habis?)
2. ✅ Cek pompa berfungsi (rusak?)
3. ✅ Cek selang (tersumbat/tercabut?)
4. ✅ Cek sensor tanah (lepas/rusak?)
5. ✅ Setelah diperbaiki, kirim `R` untuk reset

### Nilai ADC Tidak Stabil

**Gejala:** Nilai ADC loncat-loncat

**Solusi:**
1. ✅ Cek koneksi kabel sensor
2. ✅ Tambah delay pembacaan:
```cpp
const unsigned long WAKTU_STABIL = 100UL;  // Naikkan dari 50 ke 100
```
3. ✅ Tambah sampel rata-rata:
```cpp
const uint8_t JUMLAH_SAMPEL = 20;  // Naikkan dari 10 ke 20
```

### Compile Error: Library Not Found

**Gejala:**
```
fatal error: Adafruit_AHTX0.h: No such file or directory
```

**Solusi:**
1. Install library yang kurang:
```
Arduino IDE → Tools → Manage Libraries
Cari: Adafruit AHTX0
Install
```
2. Restart Arduino IDE
3. Compile ulang

---

## 📊 Spesifikasi Teknis

| Parameter | Nilai |
|-----------|-------|
| Tegangan Input | 5V DC (via USB/adapter) |
| Konsumsi Arus (idle) | ~100 mA |
| Konsumsi Arus (pompa aktif) | Tergantung pompa |
| Interval Pembacaan | 2 detik |
| Periode Resap | 10 menit |
| Durasi Manual | 30 detik |
| Fault Detection | 3 kegagalan |
| Komunikasi | UART (9600 baud) |
| I2C Speed | 100 kHz (default) |

---

## 📁 Struktur File

```
Project_Penyiraman/
├── Project_Penyiraman.ino      # File utama Arduino
├── model_siram.h                # Model Decision Tree AI
├── README.md                    # Dokumentasi ini
├── README_AI.md                 # Dokumentasi upgrade AI
├── UPGRADE_AI.md                # Panduan upgrade
├── DOKUMENTASI.md               # Dokumentasi detail
├── PANDUAN_BLUETOOTH.md         # Panduan Bluetooth lengkap
├── wiring.svg                   # Diagram wiring (SVG)
├── wiring_ilustrasi.svg         # Diagram wiring ilustrasi
├── Project_Penyiraman_backup.ino   # Backup versi lama
└── Project_Penyiraman_old.ino      # Backup versi lama
```

---

## 🔄 Changelog

### Version 2.0 (AI Mode)
- ✅ Decision Tree AI untuk prediksi durasi
- ✅ Sensor I2C: AHT20, BMP280, BH1750
- ✅ Periode penyerapan 10 menit
- ✅ Fault detection 3-strike system
- ✅ Toleransi kesalahan sensor I2C
- ✅ Perintah baru: R (reset gangguan)

### Version 1.0 (Threshold Mode)
- ✅ Sensor kelembapan tanah
- ✅ Kontrol relay/pompa
- ✅ Bluetooth HC-08
- ✅ Mode kalibrasi
- ✅ Perintah: S, N, F, A, K, B, ?

---

## 📄 License

MIT License - Bebas digunakan dan dimodifikasi untuk keperluan pribadi maupun komersial.

---

## 👨‍💻 Author

Project Penyiraman Otomatis dengan AI Decision Tree

---

## 🙏 Acknowledgments

- Adafruit Industries untuk library sensor
- Christopher Laws untuk library BH1750
- Arduino Community

---

## 📞 Support

Jika ada masalah:
1. Cek [Troubleshooting](#-troubleshooting)
2. Lihat dokumentasi lengkap di `DOKUMENTASI.md`
3. Cek Serial Monitor untuk error message
4. Test sensor satu per satu
5. Gunakan MODE_KALIBRASI untuk debugging

---

**Happy Gardening! 🌱**


LINK CANVA
https://www.canva.com/design/DAHdwgGLjgU/7vBrBjhgEJgMWGivWCx9Qw/edit

LINK WEBSITE
https://hanseuu.github.io/smirsweb/
