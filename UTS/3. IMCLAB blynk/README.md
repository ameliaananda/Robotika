# Laporan Riset Modul 3: IMCLAB Blynk
**Topik:** Pengendalian Kecepatan Motor DC dan Pemantauan RPM Berbasis Blynk IoT Cloud & Serial CLI pada ESP32  
**Sumber Pengamatan:** Dokumentasi kode program utama firmware ESP32 (Kompatibel Arduino Core 2.x & 3.x)

---

## 1. Ringkasan Riset
Pengujian ini membahas implementasi sistem kendali motor DC (ON/OFF dan pengaturan kecepatan PWM) sekaligus pemantauan kecepatan putaran (*Revolution Per Minute* / RPM) menggunakan **Blynk IoT Cloud** yang dipadukan dengan antarmuka **Serial CLI** (*hybrid control*) pada kit iMCLab berbasis ESP32. 

Sistem memanfaatkan koneksi Wi-Fi untuk menyinkronkan empat *datastream* virtual pin pada dashboard Blynk (`V0` untuk telemetri RPM, `V1` untuk keluaran PWM aktual, `V2` untuk slider kecepatan PWM, dan `V3` untuk saklar ON/OFF motor). Di sisi perangkat keras, pembacaan RPM dilakukan secara *real-time* menggunakan sensor *speed encoder/optocoupler* pada **GPIO 13** dengan mekanisme *Interrupt Service Routine* (ISR) dan *debouncing* perangkat lunak sebesar `500 µs`. Data telemetri dikirimkan secara periodik setiap 1 detik (`1000 ms`) menggunakan `BlynkTimer`.

---

## 2. Tujuan dan Pertanyaan Riset
Tujuan utama dari modul ini adalah mengintegrasikan kendali perangkat keras motor DC ke dalam ekosistem Internet of Things (IoT) menggunakan Blynk Cloud serta menerapkan pembacaan kecepatan putar aktual menggunakan interupsi perangkat keras.

**Pertanyaan inti:** Bagaimana ESP32 mengintegrasikan dua jalur kendali (*hybrid*: Blynk IoT dan Serial CLI), mengatur sinyal PWM yang kompatibel lintas versi *core*, serta menghitung nilai RPM secara akurat menggunakan sensor *encoder*?

---

## 3. Dasar Kerja Sistem
Skema alur transmisi sinyal dan kendali *hybrid* pada sistem ini ditampilkan sebagai berikut:

```text
   Blynk IoT Cloud (Smartphone / Web)       Komputer (Serial CLI)
    │ (V0=RPM, V1=PWM, V2=Slider, V3=SW)     │ (1, 0, +, -, PWM:xxx, R)
    └───────────────────┬────────────────────┘
                        ▼  (Wi-Fi / USB Serial 115200 bps)
                      ESP32
    ├── GPIO 2   ──────────► LED Indikator (Onboard)
    ├── GPIO 27 & 26 ──────► Arah Penggerak Motor (HIGH, LOW)
    ├── GPIO 12  ──────────► Sinyal PWM (Enable Motor, 30 kHz)
    └── GPIO 13  ◄────────── Sensor Speed Encoder (Interrupt FALLING)
```

Perhitungan kecepatan putaran motor (RPM) dilakukan setiap interval `1000 ms` (1 detik) dengan membagi jumlah pulsa (`pulseCount`) terhadap jumlah lubang piringan *encoder* (`ENCODER_HOLES = 2`), kemudian dikalikan 60:

$$\text{revPerSec} = \frac{\text{pulseCount}}{\text{ENCODER\_HOLES}}$$

$$\text{RPM} = \text{revPerSec} \times 60$$

Sementara itu, persentase *duty cycle* PWM 8-bit (skala `0..255`) dihitung dengan persamaan:

$$\text{Siklus Kerja (\%)} = \frac{\text{Nilai PWM}}{255} \times 100\%$$

---

## 4. Alat, Bahan, dan Konfigurasi

| Komponen / Parameter | Konfigurasi Sistem |
| :--- | :--- |
| **Mikrokontroler** | ESP32 pada kit modul iMCLab (Kompatibel Core 2.x & 3.x) |
| **Aktuator** | Motor DC beserta rangkaian driver penggeraknya |
| **Sensor RPM** | *Speed Encoder / Optocoupler* (`ENCODER_HOLES = 2`) |
| **Platform IoT** | Blynk IoT Cloud (`TMPL6htwVkLiD` / `iMCLab Motor`) |
| **Pin Indikator LED** | GPIO 2 (`PIN_LED`) |
| **Pin Arah Motor** | GPIO 27 (`PIN_MOTOR_IN1`) dan GPIO 26 (`PIN_MOTOR_IN2`) |
| **Pin Enable / PWM** | GPIO 12 (`PIN_MOTOR_ENA`) |
| **Pin Sensor Encoder** | GPIO 13 (`PIN_RPM_SENSOR`, mode `INPUT_PULLUP`) |
| **Modulasi PWM** | Frekuensi 30 kHz, resolusi 8-bit (`0..255`), *channel* `0` (Core 2.x) |
| **Kecepatan Serial** | 115.200 bps |
| **Debounce Sensor** | `500 µs` (`DEBOUNCE_TIME_US`) |
| **Interval Telemetri** | `1000 ms` (`blynkTimer.setInterval`) |

---

## 5. Metode Eksperimental
Langkah-langkah pengujian mengacu pada struktur program yang tersedia:
1. Menghubungkan board ESP32 pada kit iMCLab ke komputer melalui kabel USB dan memastikan sensor *encoder* terhubung ke GPIO 13.
2. Menyesuaikan kredensial Wi-Fi (`ssid`, `pass`) dan *Auth Token* Blynk (`BLYNK_TEMPLATE_ID`, `BLYNK_TEMPLATE_NAME`, `BLYNK_AUTH_TOKEN`) pada kode program.
3. Mengunggah program ke ESP32 menggunakan Arduino IDE (dapat menggunakan ESP32 Arduino Core 2.x maupun 3.x).
4. Membuka Serial Monitor pada *baud rate* `115200` untuk memverifikasi status koneksi Wi-Fi/Blynk serta pesan inisialisasi `iMCLab ESP32 - Blynk & RPM Controller Ready`.
5. Menguji kendali motor melalui aplikasi/dashboard **Blynk** menggunakan widget Switch (`V3`) dan Slider (`V2`), lalu mengamati pembaruan nilai RPM (`V0`) dan PWM aktual (`V1`).
6. Menguji kendali lokal melalui **Serial CLI** dengan mengirimkan perintah `1`, `0`, `+`, `-`, `PWM:xxx`, dan `R`.
7. Mengamati sinkronisasi dua arah: perubahan yang dilakukan lewat Serial CLI otomatis memperbarui tampilan widget di dashboard Blynk, dan sebaliknya.

---

## 6. Hasil dan Dokumentasi

### 6.1 Pemetaan Datastream Blynk IoT

| Virtual Pin | Tipe & Arah Data | Fungsi pada Dashboard |
| :---: | :--- | :--- |
| `V0` | Float (Device → Blynk) | Telemetri pembacaan kecepatan **RPM** aktual |
| `V1` | Integer `0..255` (Device → Blynk) | Menampilkan keluaran **PWM** aktual |
| `V2` | Integer `0..255` (Blynk ↔ Device) | Slider pengatur kecepatan **PWM** |
| `V3` | Switch `0/1` (Blynk ↔ Device) | Saklar **ON/OFF** motor (default `200` saat ON dari `0`) |

### 6.2 Pemetaan Perintah Serial CLI

| Input Perintah | Status Motor & LED | Nilai PWM (GPIO 12) | Efek / Keluaran Serial |
| :---: | :---: | :---: | :--- |
| `1` | ON (`HIGH`) | `200` (atau nilai aktif) | `[CLI] Motor ON \| PWM: ... \| RPM: ...` |
| `0` | OFF (`LOW`) | `0` | `[CLI] Motor OFF` |
| `+` | ON (`HIGH`) | `+10` (maks `255`) | `[CLI] Kecepatan NAIK -> PWM: ... \| RPM: ...` |
| `-` | Mengikuti PWM | `-10` (min `0`) | `[CLI] Kecepatan TURUN -> PWM: ... \| RPM: ...` |
| `PWM:xxx` | Mengikuti PWM | `xxx` (`0..255`) | `[CLI] Direct PWM Set -> ... \| RPM: ...` |
| `R` / `r` | Tidak berubah | Tidak berubah | `[TELEMETRY] RPM: ... \| PWM: ...` |

---

## 7. Pembahasan
Implementasi Modul 3 ini memiliki peningkatan signifikan dibanding modul sebelumnya pada tiga aspek utama:

1. **Kompatibilitas Lintas Versi Core:** Melalui fungsi `initPWM()` dan `writePWM()` yang menggunakan direktif praprosesor `#if defined(ESP_ARDUINO_VERSION_MAJOR) && ESP_ARDUINO_VERSION_MAJOR >= 3`, program dapat dikompilasi tanpa perubahan kode baik pada Arduino-ESP32 **Core 2.x** (`ledcSetup`/`ledcAttachPin`) maupun **Core 3.x** (`ledcAttach`).
2. **Pembacaan RPM Berbasis Interupsi (ISR):** Penambahan sensor *encoder* pada GPIO 13 dengan fungsi `IRAM_ATTR encoderISR()` memungkinkan ESP32 menghitung pulsa piringan secara akurat tanpa melewatkan transisi sinyal akibat kesibukan loop utama (`Blynk.run()`). Filter *debounce* perangkat lunak sebesar `500 µs` ditambahkan untuk meredam *noise* pulsa palsu.
3. **Sinkronisasi Hybrid (IoT & Lokal):** Setiap kali perintah diterima dari Serial CLI maupun Blynk (`BLYNK_WRITE`), fungsi `applyMotorControl()` langsung menulis ulang nilai ke `V1`, `V2`, dan `V3`. Saat perangkat baru terhubung ke server, fungsi `BLYNK_CONNECTED()` memanggil `Blynk.syncVirtual(V2)` dan `V3` sehingga status terakhir di dashboard tetap terjaga.

Sebagai catatan teknis, perintah `Serial` masih dapat berjalan meskipun motor tetap dikendalikan satu arah (`PIN_MOTOR_IN1 = HIGH`, `PIN_MOTOR_IN2 = LOW`). Selain itu, pada saat `computeRPM()` melakukan `detachInterrupt()` untuk membaca dan mereset `pulseCount`, durasi penghentian interupsi sangat singkat sehingga dampaknya minimal pada putaran rendah hingga menengah, namun pada proyek lanjutan dapat digantikan dengan *critical section* (`noInterrupts()`/`interrupts()`).

---

## 8. Keterbatasan dan Saran Pengembangan

* **Keterbatasan Pengujian:**
  * Ketergantungan pada koneksi Wi-Fi lokal dan server Blynk Cloud (`Blynk.begin()` bersifat *blocking*, sehingga program akan berhenti di `setup()` jika Wi-Fi gagal terhubung).
  * Kredensial Wi-Fi (`ssid`, `pass`) dan `BLYNK_AUTH_TOKEN` masih ditulis secara *hardcoded* di dalam kode sumber.
  * Belum dilampirkan tabel perbandingan data kuantitatif antara nilai PWM dan RPM aktual hasil pengukuran fisik.
* **Saran Pengembangan:**
  * Menggunakan `Blynk.config()` dan `WiFi.begin()` *non-blocking* agar Serial CLI tetap bisa digunakan meskipun jaringan Wi-Fi sedang terputus.
  * Menyembunyikan kredensial Wi-Fi dan *Auth Token* ke dalam file header terpisah sebelum diunggah ke repositori publik GitHub.
  * Menambahkan kendali arah putaran motor (CW/CCW) melalui virtual pin tambahan pada dashboard Blynk.

---

## 9. Kesimpulan
Eksperimen Modul 3 (*IMCLAB Blynk*) berhasil mengimplementasikan sistem kendali motor DC *hybrid* berbasis **Blynk IoT Cloud** dan **Serial CLI** pada mikrokontroler ESP32. Firmware mendukung pengaturan kecepatan PWM 8-bit pada frekuensi 30 kHz yang kompatibel dengan Arduino Core 2.x maupun 3.x, dilengkapi pembacaan kecepatan putaran aktual (RPM) berbasis interupsi sensor *encoder* dengan *debounce* 500 µs, serta mampu mengirimkan dan menyinkronkan data telemetri (`V0`–`V3`) setiap 1 detik.

---

## 10. Sumber Data
* Berkas program utama firmware ESP32: Modul 03 Blynk Control & RPM Monitoring iMCLab.
