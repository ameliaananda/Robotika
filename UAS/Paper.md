# PROJECT REPORT UAS --- ROBOTIKA
## Implementasi Kendali Robot Mobil Berbasis Deteksi Objek YOLOv8 dan Kendali Manual Menggunakan ESP32

### Keterangan Identitas
| Keterangan | Detail |
| :--- | :--- |
| **Nama** | [Amelia Ananda Putri Lestari] |
| **NPM** | [23081010051] |
| **Program Studi** | Informatika, UPN "Veteran" Jawa Timur |
| **Mata Kuliah** | Robotika |
| **Kelas** | Robotika A081 |
| **Dosen Pengampu** | Prof. Basuki Rahmat |
| **Jenis Laporan** | Individu / Kelompok |

---

## Abstrak
Perkembangan kecerdasan buatan dan visi komputer memungkinkan robot bergerak tidak hanya dikendalikan secara manual oleh manusia, tetapi juga merespons lingkungan sekitarnya secara otomatis. Proyek ini membahas implementasi sistem kendali gerak robot mobil dua motor DC berbasis deteksi objek menggunakan **YOLOv8** serta mode kendali manual melalui antarmuka terminal dengan mikrokontroler **ESP32**. Sistem dibagi menjadi dua bagian, yaitu komputer (Python) untuk menjalankan antarmuka pengguna dan inferensi model visi komputer, serta ESP32 sebagai pengendali aktuator motor. Pada mode manual (`keyboard_control.py`), pengguna memasukkan karakter perintah melalui terminal untuk menggerakkan robot maju, belok kiri, belok kanan, mundur, dan berhenti. Pada mode deteksi objek (`yolo_robot.py`), kamera laptop menangkap citra berukuran 640×480 piksel, lalu model `yolov8n.pt` mendeteksi objek beserta nilai kepercayaan (*confidence score*). Perintah dikirimkan melalui komunikasi serial USB pada *baud rate* 115200 melalui port `COM11` ke ESP32. Apabila objek terdeteksi dengan *confidence* lebih dari 0,70, program mengirim perintah berhenti (`0`), sedangkan jika kurang dari atau sama dengan 0,70, program mengirim perintah maju (`1`). Berdasarkan pemeriksaan kode sumber, sistem telah mengintegrasikan pembacaan kamera, inferensi YOLOv8, visualisasi *bounding box*, dan pengiriman karakter serial ke ESP32. Namun, evaluasi kuantitatif seperti akurasi deteksi, *frame rate* (FPS), waktu respons dari deteksi hingga motor berhenti, serta tingkat keberhasilan pada berbagai kondisi pencahayaan belum diukur dan menjadi saran untuk pengembangan berikutnya.

**Kata kunci:** kecerdasan buatan, computer vision, YOLOv8, ESP32, robot mobil, komunikasi serial, kendali robot.

---

## 1. Pendahuluan
Robot bergerak umumnya memerlukan antarmuka kendali agar dapat menjalankan tugas navigasi sesuai kebutuhan pengguna. Pada tahap pengujian awal maupun pengoperasian langsung, kendali manual melalui perangkat komputer atau terminal tetap diperlukan untuk memastikan arah putaran motor dan respons perangkat keras bekerja dengan benar. Namun, untuk meningkatkan fleksibilitas interaksi robot dengan lingkungan sekitar, diperlukan kemampuan persepsi visual agar robot dapat mengenali keberadaan objek di hadapannya.

Salah satu teknologi visi komputer yang dapat diterapkan untuk mengenali objek secara *real-time* adalah **You Only Look Once (YOLOv8)** dari Ultralytics. Model ini mampu mendeteksi berbagai kelas objek dalam satu kali pemrosesan citra dan menghasilkan koordinat *bounding box*, nama kelas, serta nilai *confidence score*. Pada proyek ini, informasi *confidence score* dari hasil deteksi dimanfaatkan oleh program Python sebagai dasar pengambilan keputusan kendali gerak robot secara sederhana.

Sistem dibangun dengan membagi proses menjadi dua bagian. Laptop menjalankan skrip Python untuk menerima input manual maupun memproses citra kamera dengan YOLOv8, sedangkan ESP32 bertugas menerima karakter perintah melalui komunikasi serial USB dan mengendalikan rangkaian penggerak motor DC. Pembagian ini memungkinkan beban komputasi visi komputer tetap dijalankan pada laptop, sementara mikrokontroler fokus pada kendali perangkat keras.

Berdasarkan latar belakang tersebut, proyek ini berfokus pada implementasi dua mode kendali pada robot mobil, yaitu kendali manual berbasis terminal dan kendali berbasis deteksi objek YOLOv8. Pembahasan diarahkan pada alur pemrosesan citra, logika pengambilan keputusan, protokol komunikasi serial, struktur perangkat lunak, serta batasan implementasi saat ini.

---

## 2. Tujuan
Tujuan pelaksanaan proyek ini adalah:
1. Mengimplementasikan program kendali manual robot mobil berbasis input terminal menggunakan Python dan PySerial.
2. Menerapkan model deteksi objek **YOLOv8n** (`yolov8n.pt`) dengan OpenCV untuk mendeteksi objek secara *real-time* melalui webcam.
3. Membangun logika pengambilan keputusan sederhana berbasis *confidence score* untuk menghasilkan perintah maju atau berhenti.
4. Mengintegrasikan program Python dengan mikrokontroler ESP32 melalui komunikasi serial USB pada *baud rate* 115200.
5. Menyediakan dokumentasi sistem, alur kerja, serta panduan menjalankan program yang dapat direplikasi.

---

## 3. Landasan Teori

### 3.1 Artificial Intelligence dan Computer Vision
*Artificial Intelligence* (AI) merupakan bidang ilmu komputer yang mengembangkan sistem agar mampu menjalankan tugas yang membutuhkan kecerdasan, seperti mengenali pola visual dan mengambil keputusan berdasarkan masukan data. *Computer vision* merupakan cabang AI yang berfokus pada bagaimana komputer dapat menangkap, memproses, dan memahami informasi dari citra atau video digital. Dalam proyek ini, *computer vision* digunakan untuk mendeteksi keberadaan objek di depan kamera dan menerjemahkan hasil deteksi tersebut menjadi perintah gerak robot.

### 3.2 YOLOv8 (You Only Look Once)
YOLOv8 merupakan arsitektur deteksi objek satu tahap (*single-stage object detector*) yang dikembangkan oleh Ultralytics. Model ringan `yolov8n.pt` (*nano*) dirancang agar dapat dijalankan dengan beban komputasi yang lebih rendah sehingga sesuai untuk pengujian *real-time* pada komputer atau laptop. Keluaran inferensi YOLOv8 mencakup koordinat *bounding box* (`xyxy`), indeks kelas objek (`cls`), serta tingkat keyakinan model (*confidence score*).

Pada proyek ini, program tidak melatih ulang (*custom training*) model dari dataset sendiri, melainkan menggunakan model pra-latih (*pre-trained*) `yolov8n.pt` dengan daftar kelas bawaan (`model.names`).

### 3.3 OpenCV
OpenCV (*Open Source Computer Vision Library*) digunakan untuk mengakses kamera laptop, mengatur resolusi citra menjadi 640×480 piksel, menggambar kotak *bounding box* pada objek yang terdeteksi, menuliskan label nama kelas di atas kotak, menampilkan jendela visualisasi `Webcam`, serta membaca penekanan tombol `q` untuk menghentikan program.

### 3.4 ESP32 dan Kendali Motor
ESP32 merupakan mikrokontroler yang digunakan untuk menerima karakter perintah serial dan mengatur keluaran digital untuk penggerak motor DC. Pada firmware robot, pin arah digunakan untuk mengatur arah putaran motor kiri dan kanan, sedangkan sinyal *Pulse Width Modulation* (PWM) melalui periferal LEDC digunakan pada pin *enable* untuk mengatur kecepatan motor.

### 3.5 Komunikasi Serial
Komunikasi serial digunakan sebagai penghubung antara laptop dan ESP32 melalui kabel USB. Pustaka **PySerial** pada Python mengirimkan satu karakter *byte* (seperti `b'1'`, `b'2'`, `b'3'`, `b'4'`, atau `b'0'`) untuk mewakili perintah gerak pada *baud rate* 115200. ESP32 membaca karakter tersebut dan mengeksekusi fungsi motor yang bersesuaian.

---

## 4. Metodologi

### 4.1 Alat dan Perangkat Lunak
Perangkat keras dan lunak yang digunakan berdasarkan kode sumber proyek adalah sebagai berikut:

| Komponen | Fungsi |
| :--- | :--- |
| Robot mobil dengan dua motor DC | Platform mekanik dan penggerak robot |
| ESP32 | Pengendali motor dan penerima perintah serial |
| Driver motor | Penghubung keluaran sinyal ESP32 dengan motor DC |
| Laptop dan webcam | Mengambil citra (640×480) dan menjalankan pemrosesan Python/YOLOv8 |
| Kabel USB | Media komunikasi serial laptop dengan ESP32 (`COM11`) |
| Python | Menjalankan program kendali manual dan deteksi objek |
| Ultralytics (YOLOv8) | Memuat model `yolov8n.pt` dan melakukan deteksi objek |
| OpenCV | Mengakses kamera dan menampilkan hasil *bounding box* |
| PySerial | Mengirim karakter perintah melalui port serial USB |
| Keyboard | Library yang diimpor pada kedua skrip Python |
| Arduino IDE | Mengunggah firmware ke ESP32 |

### 4.2 Arsitektur Sistem

#### A. Alur Kerja Mode Kendali Manual (`keyboard_control.py`)
1. Program membuka koneksi serial ke port `COM11` pada *baud rate* 115200.
2. Pengguna memasukkan perintah karakter (`1`, `2`, `3`, `4`, `0`, atau `q`) melalui terminal.
3. Program memvalidasi input dan mengirimkan *byte* perintah yang sesuai ke ESP32.
4. ESP32 membaca karakter dan menggerakkan motor sesuai perintah.

```text
Pengguna memasukkan input [1/2/3/4/0/q] pada terminal
                         │
                         ▼
         Program Python (keyboard_control.py)
                         │
                         ▼
           Komunikasi serial USB (115200)
                         │
                         ▼
                       ESP32
                         │
                         ▼
                Driver dan motor DC
                         │
                         ▼
                 Gerakan robot mobil
```

#### B. Alur Kerja Mode Deteksi Objek (`yolo_robot.py`)
1. Program membuka koneksi serial ke port `COM11` pada *baud rate* 115200.
2. OpenCV menginisialisasi webcam dengan resolusi 640×480 piksel.
3. Model `yolov8n.pt` dimuat untuk mendeteksi objek pada setiap *frame* video secara *streaming*.
4. Untuk setiap objek (*bounding box*) yang terdeteksi, program menggambar kotak, menampilkan nama kelas, dan menghitung nilai *confidence score*.
5. Program mengevaluasi nilai *confidence*: jika lebih besar dari `0.70`, kirim karakter `0` (STOP); jika tidak, kirim karakter `1` (FORWARD).
6. ESP32 menerima karakter melalui serial USB dan mengatur motor DC.

```text
                Webcam laptop (640x480)
                          │
                          ▼
               OpenCV membaca frame citra
                          │
                          ▼
         Inferensi deteksi objek (YOLOv8n.pt)
                          │
                          ▼
          Gambar bounding box & label kelas
                          │
                          ▼
           Evaluasi nilai confidence score
             ├── > 0.70  ──► Kirim '0' (STOP)
             └── <= 0.70 ──► Kirim '1' (FORWARD)
                          │
                          ▼
            Komunikasi serial USB (115200)
                          │
                          ▼
                        ESP32
                          │
                          ▼
                 Driver dan motor DC
                          │
                          ▼
                  Gerakan robot mobil
```

### 4.3 Pemetaan Perintah Serial
Protokol karakter yang digunakan pada kedua program Python adalah sebagai berikut:

| Karakter Serial | Perintah | Mode Manual (`keyboard_control.py`) | Mode YOLOv8 (`yolo_robot.py`) |
| :---: | :--- | :--- | :--- |
| `1` | **Forward (Maju)** | Input `1` | Objek terdeteksi dengan `confidence <= 0.70` |
| `2` | **Turn Left (Belok Kiri)** | Input `2` | Tidak digunakan |
| `3` | **Turn Right (Belok Kanan)** | Input `3` | Tidak digunakan |
| `4` | **Backward (Mundur)** | Input `4` | Tidak digunakan |
| `0` | **Stop (Berhenti)** | Input `0` | Objek terdeteksi dengan `confidence > 0.70` atau tekan `q` |

### 4.4 Prosedur Pengujian
Tahapan menjalankan dan menguji sistem dilakukan sebagai berikut:
1. Menghubungkan ESP32 ke laptop menggunakan kabel USB.
2. Memastikan nomor port serial sesuai (pada kode sumber ditetapkan `COM11`).
3. Mengunggah firmware `Robot.ino` ke ESP32 melalui Arduino IDE, lalu menutup Serial Monitor.
4. Memastikan file model `yolov8n.pt` tersedia atau dapat diunduh otomatis saat skrip dijalankan.
5. Menjalankan `keyboard_control.py` untuk memverifikasi kelima arah gerak dasar robot.
6. Menjalankan `yolo_robot.py` untuk menguji respons robot terhadap objek yang terdeteksi di depan kamera.
7. Mengakhiri program dengan menekan tombol `q` agar robot berhenti (`0`) pada mode YOLOv8.

---

## 5. Implementasi dan Hasil

### 5.1 Implementasi Kendali Manual (`keyboard_control.py`)
Program membuka koneksi serial ke `COM11` pada *baud rate* 115200. Apabila port gagal dibuka, program menampilkan pesan kesalahan dan keluar. Di dalam perulangan utama `while True`, program meminta input pengguna melalui `input("Input [1/2/3/4/0/q]: ")`, lalu mengirimkan karakter biner `b'1'`, `b'2'`, `b'3'`, `b'4'`, atau `b'0'` ke ESP32. Input `q` digunakan untuk menghentikan perulangan.

### 5.2 Implementasi Deteksi Objek (`yolo_robot.py`)
Program menginisialisasi webcam menggunakan `cv2.VideoCapture(0)` dengan lebar `640` piksel dan tinggi `480` piksel, lalu memuat model `YOLO("yolov8n.pt")`. Setiap *frame* diproses secara *streaming* (`stream=True`). Pada setiap *bounding box* yang ditemukan, program:
* Menggambar persegi panjang berwarna magenta `(255, 0, 255)` dengan ketebalan 3 piksel.
* Menghitung nilai `confidence` dengan pembulatan dua angka di belakang koma (`math.ceil((box.conf[0] * 100)) / 100`).
* Menampilkan nama kelas objek (`classNames[cls]`) menggunakan teks berwarna biru di atas *bounding box*.
* Mengirimkan karakter `b'0'` jika `confidence > 0.70`, atau `b'1'` pada kondisi sebaliknya.

Ketika pengguna menekan tombol `q` pada jendela tampilan OpenCV, program mengirimkan perintah berhenti (`b'0'`), menghentikan perulangan, melepas akses kamera (`cap.release()`), dan menutup seluruh jendela (`cv2.destroyAllWindows()`).

### 5.3 Ringkasan Hasil Berdasarkan Pemeriksaan Kode
| Aspek | Hasil yang Dapat Diverifikasi dari Kode |
| :--- | :--- |
| Koneksi Serial | Kedua program terhubung ke `COM11` pada `115200` baud menggunakan PySerial |
| Kendali Manual | Mendukung input `1` (maju), `2` (kiri), `3` (kanan), `4` (mundur), `0` (stop), dan `q` (keluar) |
| Inisialisasi Kamera | OpenCV membaca kamera indeks `0` dengan resolusi `640x480` |
| Deteksi Objek | Menggunakan model `yolov8n.pt` dari Ultralytics dengan visualisasi *bounding box* dan label kelas |
| Logika Kendali AI | Mengirim `0` (STOP) saat `confidence > 0.70` dan `1` (FORWARD) saat `confidence <= 0.70` |
| Prosedur Keluar | Mode YOLOv8 mengirim `0` (STOP) sebelum melepas kamera saat tombol `q` ditekan |

*(Catatan: Pengujian belum dilengkapi tabel pengukuran berulang, nilai akurasi deteksi, kecepatan pemrosesan/FPS, jarak efektif kamera, maupun waktu respons motor. Data kuantitatif tersebut tidak dicantumkan agar laporan tidak menyajikan angka yang belum diukur).*

---

## 6. Pembahasan
Implementasi ini memperlihatkan integrasi antara pemrosesan visi komputer di laptop dan kendali aktuator di ESP32. Keunggulan dari pembagian tugas ini adalah model YOLOv8 dapat dijalankan menggunakan sumber daya komputasi laptop tanpa membebani memori mikrokontroler.

Meskipun kedua skrip telah mencakup fungsi dasar yang dibutuhkan, terdapat beberapa catatan teknis yang perlu diperhatikan dari pemeriksaan kode:
1. **Struktur percabangan pada `keyboard_control.py`:** Penggunaan beberapa blok `if` terpisah diikuti `elif` dan `else` pada akhir blok dapat menyebabkan pesan `"Perintah tidak dikenal..."` ikut tercetak ketika pengguna memasukkan `'1'`, `'2'`, atau `'3'`. Mengubah rangkaian `if` tersebut menjadi `elif` akan memperbaiki logika keluaran terminal.
2. **Penutupan port serial pada `keyboard_control.py`:** Baris `ser.close()` berada setelah `break`, sehingga tidak pernah tereksekusi ketika pengguna menekan `q`. Perintah tersebut sebaiknya diletakkan sebelum `break` atau di luar perulangan `while True`.
3. **Kondisi tidak ada objek pada `yolo_robot.py`:** Logika pengiriman karakter serial (`b'0'` atau `b'1'`) berada di dalam perulangan `for box in boxes:`. Akibatnya, jika kamera tidak mendeteksi objek apa pun pada suatu *frame*, program tidak mengirimkan karakter pembaruan baru ke ESP32. Selain itu, apabila terdapat beberapa objek dalam satu *frame* dengan nilai *confidence* yang berbeda, perintah serial akan dikirim berulang kali sesuai jumlah kotak yang terdeteksi.
4. **Penggunaan variabel *unused*:** Kedua skrip mengimpor modul `keyboard`, namun pembacaan input pada `keyboard_control.py` menggunakan fungsi bawaan `input()` dan pada `yolo_robot.py` menggunakan `cv2.waitKey(1)`.

---

## 7. Kendala dan Solusi
| Potensi Kendala | Penanganan atau Pengembangan |
| :--- | :--- |
| Port serial `COM11` sedang digunakan | Tutup Serial Monitor Arduino IDE atau aplikasi lain yang mengakses port tersebut |
| Nomor port COM berbeda di komputer lain | Periksa nomor port ESP32 melalui Device Manager dan ubah nilai variabel `port` |
| Pesan "Perintah tidak dikenal" muncul saat input valid | Ubah rangkaian `if` pada `keyboard_control.py` menjadi `if / elif / else` |
| Port serial tidak tertutup saat keluar | Pindahkan `ser.close()` sebelum `break` atau di luar perulangan |
| Tidak ada perintah baru saat tidak ada objek terdeteksi | Tambahkan logika status *frame* di luar perulangan `for box in boxes:` |
| Belum tersedia data performa kuantitatif | Lakukan pengujian berulang untuk mencatat FPS, waktu respons, dan akurasi berhenti |

---

## 8. Kesimpulan dan Rencana Pengembangan

### 8.1 Kesimpulan
Berdasarkan implementasi kode sumber yang telah dibuat, sistem kendali robot mobil menggunakan dua mode—yaitu kendali manual berbasis terminal (`keyboard_control.py`) dan kendali otomatis berbasis deteksi objek YOLOv8 (`yolo_robot.py`)—telah terintegrasi dengan komunikasi serial USB menuju ESP32 pada *baud rate* 115200. Pada mode manual, pengguna dapat mengirimkan lima perintah gerak dasar. Pada mode YOLOv8, sistem mendeteksi objek pada resolusi 640×480 piksel, menampilkan *bounding box* serta label kelas, dan mengirimkan perintah berhenti (`0`) ketika nilai *confidence* melebihi 0,70 atau perintah maju (`1`) pada kondisi di bawah atau sama dengan 0,70.

### 8.2 Rencana Pengembangan
Pengembangan selanjutnya yang disarankan meliputi:
1. Memperbaiki struktur `if/elif` dan posisi `ser.close()` pada `keyboard_control.py`.
2. Mengoptimalkan logika pengiriman serial pada `yolo_robot.py` agar hanya mengirim perintah satu kali per *frame* berdasarkan status ada/tidaknya objek dengan `confidence > 0.70`.
3. Menambahkan *bounding box* spesifik atau posisi horizontal objek agar robot tidak hanya berhenti, tetapi juga dapat bermanuver menghindar ke kiri atau ke kanan.
4. Melakukan pengujian kuantitatif untuk mengukur latensi inferensi, FPS, jarak deteksi efektif, serta konsistensi gerak robot.

---

## 9. Struktur Berkas Proyek
| Berkas | Keterangan |
| :--- | :--- |
| `Robot.ino` | Firmware ESP32 untuk mengendalikan motor DC melalui PWM |
| `keyboard_control.py` | Program kendali manual robot melalui input terminal |
| `yolo_robot.py` | Program deteksi objek YOLOv8 dan pengiriman perintah serial |
| `yolov8n.pt` | File bobot model YOLOv8 nano |
| `requirements.txt` | Daftar dependensi library Python |

---

## 10. Cara Menjalankan Program

### 10.1 Persiapan
Pastikan Python dan Arduino IDE telah terpasang. Instal library yang diperlukan melalui terminal:
```bash
python -m pip install opencv-python ultralytics pyserial keyboard
```

### 10.2 Mengunggah Firmware
1. Buka `Robot.ino` menggunakan Arduino IDE.
2. Pilih board ESP32 yang sesuai dan pilih port COM perangkat.
3. Unggah program ke board ESP32.
4. Tutup Serial Monitor setelah proses unggah selesai.

### 10.3 Menjalankan Program Kendali
Pastikan nilai `port = "COM11"` pada kode sudah sesuai dengan port ESP32 di komputer Anda.

Untuk menjalankan **mode kendali manual**:
```bash
python keyboard_control.py
```

Untuk menjalankan **mode deteksi objek YOLOv8**:
```bash
python yolo_robot.py
```

Tekan tombol **`q`** pada jendela kamera (mode YOLOv8) atau ketik **`q`** pada terminal (mode manual) untuk mengakhiri program.

---

## Referensi
1. Jocher, G., Chaurasia, A., & Qiu, J. (2023). *Ultralytics YOLOv8*. https://github.com/ultralytics/ultralytics
2. Espressif Systems. (n.d.). *LED Control (LEDC) --- Arduino-ESP32 Documentation*. https://documentation.espressif.com/projects/arduino-esp32/en/latest/libraries/ledc.html
3. Bradski, G. (2000). The OpenCV Library. *Dr. Dobb's Journal of Software Tools*.
4. Sumber implementasi primer: `keyboard_control.py`, `yolo_robot.py`, dan `Robot.ino`.

**Catatan integritas akademik:** Laporan ini disusun berdasarkan *source code* proyek yang tersedia. Bagian hasil tidak menambahkan angka akurasi, FPS, atau waktu respons yang belum diukur. Sebelum pengumpulan atau publikasi, lengkapi keterangan identitas dan tambahkan dokumentasi foto atau tangkapan layar pengujian yang benar-benar berasal dari demonstrasi.
