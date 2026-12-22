# Laporan Riset Modul 2: IMCLAB Python Arduino
**Topik:** Pengendalian Kecepatan Motor DC Menggunakan PWM Berbasis Komunikasi Serial (Python/Jupyter) pada ESP32  
**Sumber Pengamatan:** Dokumentasi kode program utama firmware ESP32 (Core 3.x)

---

## 1. Ringkasan Riset
Pengujian ini bertujuan mengamati keterkaitan antara perintah berbasis komunikasi serial dari komputer (Python/Jupyter), respons keluaran digital ESP32, serta pengaturan daya (*duty cycle*) pada penggerak motor kit iMCLab. Sistem dirancang untuk membaca masukan string perintah seperti `'1'`, `'0'`, `'+'`, `'-'`, dan format nilai absolut `'PWM:0..255'` yang diakhiri karakter baris baru (`\n` atau `\r`). 

Ketika sinyal `'1'` dikirim, indikator LED akan menyala bersamaan dengan pengaktifan sinyal PWM ke modul penggerak motor (nilai bawaan `200` atau nilai aktif sebelumnya). Perintah `'+'` dan `'-'` mengubah nilai PWM secara bertahap sebesar `10`. Sebaliknya, transmisi sinyal `'0'` akan memadamkan LED, menghentikan pengiriman PWM ke motor, serta mereset status kesalahan (*fault*). Firmware juga dilengkapi mekanisme keamanan *command timeout* sebesar 2000 ms untuk mematikan motor secara otomatis apabila komunikasi dari komputer terhenti.

---

## 2. Tujuan dan Pertanyaan Riset
Tujuan utama dari eksperimen ini adalah memverifikasi penerimaan instruksi serial berbasis teks (*non-blocking*), konfigurasi pin keluaran digital, penerapan sinyal PWM menggunakan antarmuka Arduino-ESP32 core 3.x (`ledcAttach`), serta mekanisme *fail-safe* pada pengendalian motor DC.

**Pertanyaan inti:** Bagaimana program logika memproses berbagai perintah teks dari Python/Jupyter menjadi aksi nyata pada indikator LED, pengaturan kecepatan motor DC, dan pelaporan status sistem?

---

## 3. Dasar Kerja Sistem
Skema alur transmisi sinyal pada sistem ini ditampilkan sebagai berikut:

```text
Komputer (Python / Jupyter / Serial Monitor)
   │  perintah '1', '0', '+', '-', atau 'PWM:0..255' + '\n' (115200 bps)
   ▼
ESP32
   ├── GPIO 2  ──────────► LED Indikator (Onboard)
   ├── GPIO 27 dan 26 ───► Arah Penggerak Motor (HIGH, LOW)
   └── GPIO 12 ──────────► Sinyal PWM (Enable Motor)
```

Konfigurasi PWM pada program menggunakan frekuensi dasar **30 kHz** dengan tingkat resolusi **8-bit**. Untuk merepresentasikannya dalam nilai persentase, rumusan *duty cycle* dihitung melalui persamaan:

$$\text{Siklus Kerja (\%)} = \frac{\text{Nilai PWM}}{255} \times 100\%$$

Perhitungan persentase ini merupakan cerminan dari besaran kendali pada skrip, bukan hasil pengukuran langsung terhadap kecepatan mekanik motor.

---

## 4. Alat, Bahan, dan Konfigurasi

| Komponen / Parameter | Konfigurasi Sistem |
| :--- | :--- |
| **Mikrokontroler** | ESP32 pada kit modul iMCLab (Arduino-ESP32 Core 3.x) |
| **Aktuator** | Motor DC beserta rangkaian driver penggeraknya |
| **Antarmuka Sistem** | Arduino IDE / Python / Jupyter Notebook dan kabel USB |
| **Pin Indikator LED** | GPIO 2 (`ledPin`) |
| **Pin Arah Motor** | GPIO 27 (`motor1Pin1`) dan GPIO 26 (`motor1Pin2`) |
| **Pin Enable / PWM** | GPIO 12 (`enable1Pin`) |
| **Kecepatan Serial** | 115.200 bps (*line ending* `\r` atau `\n`) |
| **Modulasi PWM** | Frekuensi 30 kHz, resolusi 8-bit (`ledcAttach`) |
| **Default Duty Cycle** | `200` (sekitar 78,4%) saat perintah `'1'` dikirim dari kondisi mati |
| **Step Perubahan PWM** | `10` untuk perintah `'+'` dan `'-'` |
| **Command Timeout** | `2000` ms (Jupyter mengulang perintah setiap 0,5 detik) |
| **Interval Telemetri** | `1000` ms (`STATE,PWM,<duty>,<led>,<fault>`) |

*Catatan: Detail teknis mengenai tipe IC penggerak, spesifikasi daya riil, dan model motor DC tidak dicantumkan secara tertulis pada berkas kode sumber, sehingga tidak dimasukkan ke dalam variabel yang diukur.*

---

## 5. Metode Eksperimental
Langkah-langkah pengujian mengacu pada program logika dan susunan alat yang terdokumentasi:
1. Menghubungkan board ESP32 pada kit iMCLab ke komputer melalui antarmuka kabel USB.
2. Membuka berkas kode program pada Arduino IDE (menggunakan *core* ESP32 versi 3.x), mengatur board dan port COM, lalu melakukan proses unggah (*upload*).
3. Membuka antarmuka serial (Serial Monitor atau skrip Python/Jupyter) dengan penyesuaian *baud rate* pada angka `115200` dan *line ending* `\n`.
4. Memastikan inisialisasi berhasil dengan munculnya pesan `READY PWM` dan `STATE,PWM,0,0,NONE`.
5. Mengirimkan perintah `'1'`, `'+'`, `'-'`, dan `'PWM:0..255'` secara berkala untuk mengamati perubahan pada LED biru, nilai telemetri, dan respons penggerak motor.
6. Menguji mekanisme pengamanan dengan menghentikan pengiriman perintah selama lebih dari 2 detik (`COMMAND_TIMEOUT`).
7. Mengirimkan perintah `'0'` untuk mematikan motor sekaligus mereset status *fault* menjadi `NONE`.

**Variabel penelitian:** Variabel bebas berupa input perintah teks serial, sedangkan variabel terikatnya adalah status logika LED, nilai *duty cycle* PWM, serta status *fault* pada telemetri.

---

## 6. Hasil dan Dokumentasi

### 6.1 Tabel Pemetaan Program Logika

| Input Perintah | Status LED (GPIO 2) | Nilai PWM (GPIO 12) | Arah Motor (GPIO 27, 26) | Respon / Efek pada Sistem |
| :---: | :---: | :---: | :---: | :--- |
| `0` | `LOW` (Padam) | `0` (0%) | `LOW, LOW` | Mematikan motor & mereset `fault` ke `NONE` |
| `1` | `HIGH` (Menyala) | `200` (atau nilai aktif) | `HIGH, LOW` | Menyalakan motor dengan `DEFAULT_DUTY = 200` |
| `+` | Mengikuti PWM | `dutyCycle + 10` (maks 255) | `HIGH, LOW` | Menaikkan *duty cycle* sebesar `10` |
| `-` | Mengikuti PWM | `dutyCycle - 10` (min 0) | `HIGH, LOW` | Menurunkan *duty cycle* sebesar `10` |
| `PWM:x` | `HIGH` jika `x > 0` | `x` (0..255) | `HIGH, LOW` (jika `x > 0`) | Mengatur PWM absolut sesuai bilangan bulat `x` |

### 6.2 Format Keluaran Telemetri Serial
Setiap kali perintah diterima, terjadi *timeout*, atau setiap selang 1 detik, ESP32 mengirimkan baris status:
```text
STATE,PWM,<dutyCycle>,<ledOn>,<fault>
```
Contoh respons normal saat motor aktif pada `200`: `STATE,PWM,200,1,NONE`.  
Contoh respons saat komunikasi terputus ≥ 2 detik: `STATE,PWM,0,0,COMMAND_TIMEOUT`.

---

## 7. Pembahasan
Hasil analisis kode menunjukkan bahwa ESP32 mampu menerjemahkan komunikasi data serial berbasis teks secara *non-blocking* (membatasi pembacaan maksimal 64 byte per iterasi `loop()`) sehingga tidak menghambat fungsi *timeout* maupun pengiriman laporan status berkala. Pada skrip ini, pengendalian arah rotasi motor tetap dibuat searah (`motor1Pin1 = HIGH` saat `dutyCycle > 0` dan `motor1Pin2 = LOW`).

Aksi integrasi antara LED dan motor terjadi di dalam fungsi `applyMotor(int duty)`. Sebagaimana dicatat dalam komentar kode, status LED aktif (`ledOn = dutyCycle > 0`) hanya berfungsi sebagai indikator bahwa sinyal penggerak telah diberikan secara perangkat lunak, bukan bukti fisik bahwa poros motor benar-benar berputar karena belum ada umpan balik sensor.

Selain itu, ditemukan catatan teknis kecil pada baris `dutyCycle = constrain(duty, 0, 300);` di dalam fungsi `applyMotor()`. Meskipun seluruh jalur masukan di `acceptCommand()` sudah dibatasi hingga maksimum `255` (sesuai resolusi 8-bit), batas atas `300` pada `constrain()` sebaiknya disesuaikan menjadi `255` demi konsistensi kode.

---

## 8. Keterbatasan dan Saran Pengembangan

* **Keterbatasan Pengujian:**
  * Belum ada perekaman langsung terhadap grafik perubahan PWM atau tangkapan layar dari Python/Jupyter.
  * Besaran frekuensi (30 kHz) dan *duty cycle* PWM baru sebatas konfigurasi di tingkat kode dan belum diuji menggunakan osiloskop.
  * Parameter mekanis seperti RPM aktual, konsumsi arus, dan torsi motor belum diukur secara kuantitatif.
* **Saran Pengembangan:**
  * Menyesuaikan batas `constrain(duty, 0, 300)` menjadi `constrain(duty, 0, 255)` agar selaras dengan resolusi PWM 8-bit.
  * Menambahkan sensor *encoder* dan fungsi *Interrupt Service Routine* (ISR) agar ESP32 dapat mengirimkan umpan balik RPM nyata ke Python/Jupyter.
  * Menambahkan fitur kontrol arah putaran motor (CW/CCW) dengan membalik logika pada GPIO 27 dan GPIO 26.

---

## 9. Kesimpulan
Eksperimen Modul 2 (*IMCLAB Python Arduino*) berhasil mengimplementasikan firmware pengendali motor DC berbasis komunikasi serial yang dirancang untuk berinteraksi dengan Python/Jupyter. Program mendukung pengaturan kecepatan dinamis melalui perintah `'1'`, `'0'`, `'+'`, `'-'`, dan `'PWM:0..255'`, kompatibel dengan ESP32 core 3.x (`ledcAttach`), serta dilengkapi fitur keamanan `COMMAND_TIMEOUT` sebesar 2000 ms dan pelaporan status berkala setiap 1000 ms.

---

## 10. Sumber Data
* Berkas program utama firmware ESP32 (PWM & Serial Control iMCLab Core 3.x).
