# Laporan Riset Modul 4: IMCLAB Blynk OTA
**Topik:** Kendali Motor DC, Telemetri RPM, dan Pembaruan Firmware Nirkabel (*Over-The-Air* / OTA) Berbasis Blynk IoT & ArduinoOTA pada ESP32  
**Sumber Pengamatan:** Dokumentasi kode program utama firmware ESP32 Modul 04 (Kompatibel Arduino Core 2.x & 3.x)

---

## 1. Ringkasan Riset
Pengembangan pada Modul 4 memperluas kemampuan sistem kendali motor DC berbasis **Blynk IoT Cloud** dan **Serial CLI** (dari modul sebelumnya) dengan menambahkan fitur **pembaruan firmware nirkabel (*Over-The-Air* / OTA)** menggunakan pustaka `ArduinoOTA` pada mikrokontroler ESP32. 

Dengan adanya fitur OTA, proses pembaruan kode program (*sketch* maupun *filesystem*) dapat dilakukan melalui jaringan Wi-Fi tanpa perlu menghubungkan kembali kabel USB ke komputer. Selain itu, sistem tetap mempertahankan seluruh fungsionalitas utama, meliputi kendali kecepatan motor DC berbasis sinyal PWM 8-bit pada frekuensi 30 kHz, sinkronisasi dua arah dengan empat *datastream* Blynk (`V0`–`V3`), serta pembacaan kecepatan putaran aktual (*RPM*) menggunakan sensor *encoder/optocoupler* berbasis interupsi perangkat keras (ISR) dengan *debounce* sebesar `500 µs`.

---

## 2. Tujuan dan Pertanyaan Riset
Tujuan utama dari eksperimen ini adalah mengintegrasikan mekanisme pembaruan firmware nirkabel (`ArduinoOTA`) ke dalam sistem IoT *hybrid* yang sudah berjalan pada ESP32, sekaligus memverifikasi kompatibilitas kode lintas versi Arduino-ESP32 Core (2.x dan 3.x).

**Pertanyaan inti:** Bagaimana `ArduinoOTA` diinisialisasi dan dijalankan berdampingan dengan `Blynk`, pembacaan interupsi *encoder* (RPM), serta antarmuka Serial CLI tanpa mengganggu stabilitas kendali motor DC?

---

## 3. Dasar Kerja Sistem
Skema alur kerja sistem kendali, telemetri, dan pembaruan OTA pada modul ini ditampilkan sebagai berikut:

```text
  Arduino IDE (OTA Upload)      Blynk IoT Cloud (Web/App)      Komputer (Serial CLI)
   │  (Hostname:                 │  (V0=RPM, V1=PWM,            │  (1, 0, +, -,
   │   iMCLab-ESP32-OTA)         │   V2=Slider, V3=Switch)      │   PWM:xxx, R)
   └──────────────┬──────────────┴──────────────┬───────────────┘
                  ▼  (Jaringan Wi-Fi / USB Serial 115200 bps)
                               ESP32
         ├── GPIO 2   ──────────► LED Indikator (Onboard)
         ├── GPIO 27 & 26 ──────► Arah Penggerak Motor (HIGH, LOW)
         ├── GPIO 12  ──────────► Sinyal PWM (Enable Motor, 30 kHz)
         └── GPIO 13  ◄────────── Sensor Speed Encoder (Interrupt FALLING)
```

Pada proses *Over-The-Air* (OTA), perangkat komputer yang menjalankan Arduino IDE harus berada dalam jaringan Wi-Fi yang sama dengan ESP32 (`ssid = "enf"`). Layanan `ArduinoOTA.handle()` yang dipanggil terus-menerus di dalam `loop()` mendengarkan permintaan pembaruan firmware, melaporkan persentase progres melalui serial, menangani kemungkinan kesalahan (`OTA_AUTH_ERROR` hingga `OTA_END_ERROR`), lalu melakukan *reboot* otomatis setelah pembaruan selesai.

Untuk perhitungan kecepatan putaran motor (RPM) dan persentase *duty cycle* PWM, digunakan persamaan:

$$\text{revPerSec} = \frac{\text{pulseCount}}{\text{ENCODER\_HOLES}}$$

$$\text{RPM} = \text{revPerSec} \times 60$$

$$\text{Siklus Kerja (\%)} = \frac{\text{Nilai PWM}}{255} \times 100\%$$

---

## 4. Alat, Bahan, dan Konfigurasi

| Komponen / Parameter | Konfigurasi Sistem |
| :--- | :--- |
| **Mikrokontroler** | ESP32 pada kit modul iMCLab (Kompatibel Core 2.x & 3.x) |
| **Aktuator** | Motor DC beserta rangkaian driver penggeraknya |
| **Sensor RPM** | *Speed Encoder / Optocoupler* (`ENCODER_HOLES = 2`) |
| **Platform IoT & OTA** | Blynk IoT Cloud (`TMPL6htwVkLiD` / `iMCLab Motor`) & `ArduinoOTA` |
| **Hostname OTA** | `iMCLab-ESP32-OTA` |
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
Langkah-langkah pengujian mengacu pada struktur program Modul 04:
1. Menghubungkan board ESP32 ke komputer melalui kabel USB **untuk pengunggahan pertama kali** (*initial flashing*).
2. Memastikan kredensial Wi-Fi (`ssid`, `pass`) dan *Auth Token* Blynk sudah sesuai pada kode program.
3. Mengunggah program menggunakan Arduino IDE, lalu membuka Serial Monitor pada `115200` bps untuk memastikan munculnya pesan `[OTA] Service ArduinoOTA Siap!` dan `iMCLab ESP32 - Blynk, RPM & OTA Ready`.
4. Mencabut kabel USB dan memberikan suplai daya eksternal (atau membiarkan tetap menyala dalam jaringan Wi-Fi yang sama).
5. Menguji kendali motor dan pemantauan RPM melalui dashboard **Blynk** (`V0`–`V3`) maupun **Serial CLI** (`1`, `0`, `+`, `-`, `PWM:xxx`, `R`).
6. Untuk menguji **pembaruan OTA**, buka menu *Port* pada Arduino IDE, pilih *network port* bernama **`iMCLab-ESP32-OTA`**, lalu lakukan proses *Upload* ulang secara nirkabel.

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

### 6.3 Penanganan *Callback* pada Layanan `ArduinoOTA`

| Event Callback | Aksi / Pesan Serial yang Dihasilkan |
| :--- | :--- |
| `onStart()` | Mendeteksi tipe pembaruan (`sketch` atau `filesystem`) dan mencetak `[OTA] Proses Update Dimulai: ...` |
| `onProgress()` | Menampilkan persentase progres pembaruan secara *real-time* (`[OTA] Progress: XX%`) |
| `onEnd()` | Mencetak `[OTA] Update Selesai! Rebooting...` sebelum ESP32 melakukan *restart* |
| `onError()` | Melaporkan jenis kegagalan (`Auth Failed`, `Begin Failed`, `Connect Failed`, `Receive Failed`, atau `End Failed`) |

---

## 7. Pembahasan
Implementasi Modul 4 menambahkan lapisan pemeliharaan perangkat (*device maintenance*) yang penting untuk sistem IoT, yaitu **Over-The-Air (OTA) Update**:

1. **Integrasi `ArduinoOTA` pada Loop Utama:** Pemanggilan `ArduinoOTA.handle()` ditempatkan di dalam `void loop()` bersama `Blynk.run()`, `blynkTimer.run()`, dan `computeRPM()`. Penempatan ini memungkinkan ESP32 tetap responsif menerima perintah kendali sambil bersiap menerima paket firmware baru kapan saja.
2. **Abstraksi PWM Lintas Versi Core:** Penggunaan blok `#if defined(ESP_ARDUINO_VERSION_MAJOR) && ESP_ARDUINO_VERSION_MAJOR >= 3` pada `initPWM()` dan `writePWM()` menjaga agar kode tetap kompatibel baik di Arduino-ESP32 Core 2.x maupun Core 3.x tanpa modifikasi manual.
3. **Catatan Teknis `onProgress()` dan Kredensial:** Pada fungsi `onProgress()`, perhitungan `(progress / (total / 100))` berisiko menghasilkan pembagian dengan nol apabila ukuran `total < 100`, sehingga lebih aman ditulis sebagai `(progress * 100U) / total`. Selain itu, untuk lingkungan produksi, layanan `ArduinoOTA` belum dilengkapi kata sandi (`ArduinoOTA.setPassword(...)`).

---

## 8. Keterbatasan dan Saran Pengembangan

* **Keterbatasan Pengujian:**
  * Pembaruan `ArduinoOTA` hanya bekerja pada jaringan lokal (LAN/Wi-Fi yang sama) antara komputer pengunggah dan ESP32.
  * Belum diterapkan autentikasi kata sandi pada layanan OTA maupun enkripsi kredensial Wi-Fi/Blynk.
  * Belum dilampirkan dokumentasi tangkapan layar proses *upload* OTA melalui Arduino IDE serta tabel perbandingan RPM aktual terhadap variasi PWM.
* **Saran Pengembangan:**
  * Menambahkan `ArduinoOTA.setPassword(...)` agar pembaruan firmware nirkabel lebih aman dari akses tidak sah di jaringan lokal.
  * Menambahkan fungsi penghentian motor otomatis di dalam `ArduinoOTA.onStart()` sebagai prosedur keselamatan agar motor tidak tetap berputar selama proses *flashing* berlangsung.
  * Memisahkan kredensial sensitif (`ssid`, `pass`, `BLYNK_AUTH_TOKEN`) ke berkas konfigurasi terpisah sebelum repositori dipublikasikan secara umum.

---

## 9. Kesimpulan
Eksperimen Modul 4 (*IMCLAB Blynk OTA*) berhasil mengintegrasikan sistem kendali motor DC *hybrid* (**Blynk IoT Cloud** dan **Serial CLI**), pemantauan kecepatan putaran motor (**RPM**) berbasis interupsi *encoder*, serta fitur pembaruan firmware nirkabel (**ArduinoOTA**) dengan *hostname* `iMCLab-ESP32-OTA`. Seluruh fitur berjalan pada satu firmware yang kompatibel dengan Arduino-ESP32 Core 2.x dan 3.x.

---

## 10. Sumber Data
* Berkas program utama firmware ESP32: Modul 04 Blynk Control, RPM Telemetry & OTA Update iMCLab.
