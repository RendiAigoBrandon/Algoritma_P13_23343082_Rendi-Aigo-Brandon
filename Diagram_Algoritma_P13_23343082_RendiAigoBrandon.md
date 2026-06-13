# Diagram_Algoritma_P13_23343082_RendiAigoBrandon

## Aktivitas Algoritma Pertemuan 13  
### Flowchart Evaluasi Arsitektur, Pair Programming, dan Refactoring

**Nama:** Rendi Aigo Brandon  
**NIM:** 23343082  
**Mata Kuliah:** Mobile Programming Lanjutan  
**Pertemuan:** 13  
**Topik:** Design Patterns: MVC, MVVM, dan Clean Architecture di Flutter  

---

## 1. Flowchart Evaluasi Arsitektur Proyek Baru

Flowchart ini digunakan untuk menentukan pola arsitektur yang tepat berdasarkan skala tim, kompleksitas domain bisnis, kebutuhan testability, dan timeline proyek.

```mermaid
flowchart TD
    A[Mulai: Proyek Flutter Baru] --> B{Berapa skala tim?}

    B -->|1-2 developer| C{Jumlah screen kurang dari 10?}
    B -->|3-6 developer| D{Domain bisnis cukup kompleks?}
    B -->|7+ developer| E[Prioritaskan Clean Architecture]

    C -->|Ya| F{Timeline sangat singkat?}
    C -->|Tidak| D

    F -->|Ya| G[Pilih MVC atau MVVM sederhana]
    F -->|Tidak| H[Pilih MVVM dengan Provider]

    D -->|Rendah-Sedang| I{Butuh testability tinggi?}
    D -->|Tinggi| J{Butuh struktur domain yang jelas?}

    I -->|Tidak terlalu| H
    I -->|Ya| K[Pilih MVVM dengan Provider atau Riverpod]

    J -->|Ya| L[Pilih Clean Architecture]
    J -->|Tidak| K

    E --> M{Aplikasi enterprise / fintech / e-commerce besar?}
    M -->|Ya| N[Clean Architecture + BLoC/Riverpod]
    M -->|Tidak| L

    G --> O[Dokumentasikan alasan: sederhana, cepat, cocok MVP kecil]
    H --> P[Dokumentasikan alasan: mudah dipelihara, cocok aplikasi kecil-menengah]
    K --> Q[Dokumentasikan alasan: state lebih terstruktur dan mudah diuji]
    L --> R[Dokumentasikan alasan: domain terpisah, scalable, maintainable]
    N --> S[Dokumentasikan alasan: tim besar, domain kompleks, testability tinggi]

    O --> T[Selesai]
    P --> T
    Q --> T
    R --> T
    S --> T
```

### Ringkasan Keputusan

| Kondisi Proyek | Arsitektur yang Disarankan | Alasan |
|---|---|---|
| Tim kecil, aplikasi sederhana, deadline cepat | MVC atau MVVM sederhana | Lebih cepat dibuat dan tidak terlalu banyak boilerplate. |
| Tim kecil-menengah, fitur mulai berkembang | MVVM + Provider | Pemisahan View dan ViewModel lebih jelas. |
| Tim menengah, butuh testability tinggi | MVVM + Riverpod/Provider | State lebih mudah diuji dan dikelola. |
| Tim besar, domain bisnis kompleks | Clean Architecture | Lapisan Presentation, Domain, dan Data membuat proyek lebih scalable. |
| Enterprise, fintech, e-commerce besar | Clean Architecture + BLoC/Riverpod | Cocok untuk proyek jangka panjang dan kolaborasi banyak developer. |

---

## 2. Flowchart Pair Programming Virtual Menggunakan VS Code Live Share

Flowchart ini menjelaskan urutan kerja pair programming virtual mulai dari membuka sesi Live Share sampai mendokumentasikan hasil sesi di GitHub.

```mermaid
flowchart TD
    A[Mulai Pair Programming] --> B[Siapkan project Flutter di VS Code]
    B --> C[Install dan aktifkan ekstensi Live Share]
    C --> D[Host membuka sesi Live Share]
    D --> E[Bagikan link sesi ke partner melalui Discord/Slack]
    E --> F[Partner bergabung ke sesi]
    F --> G[Tentukan peran awal: Driver dan Navigator]

    G --> H[Driver menulis kode]
    H --> I[Navigator mengarahkan struktur, logika, dan keputusan arsitektur]
    I --> J[Implementasikan satu ViewModel bersama]

    J --> K{Apakah ViewModel sudah sesuai MVVM?}
    K -->|Belum| L[Perbaiki pemisahan logika dari View ke ViewModel]
    L --> J

    K -->|Sudah| M[Ganti peran Driver dan Navigator setelah 15 menit]
    M --> N[Lanjutkan implementasi atau perbaikan kode]

    N --> O[Code review singkat]
    O --> P{Ada error atau struktur kurang rapi?}
    P -->|Ada| Q[Refactor ringan dan perbaiki error]
    Q --> O

    P -->|Tidak ada| R[Commit perubahan ke GitHub]
    R --> S[Buat catatan sesi di README atau PAIR_SESSION.md]
    S --> T[Isi catatan: fitur, keputusan arsitektur, kendala, pembelajaran]
    T --> U[Selesai]
```

### Langkah Pair Programming

1. Membuka project Flutter di VS Code.
2. Memastikan ekstensi **Live Share** sudah terpasang.
3. Host menjalankan sesi Live Share dan membagikan link ke partner.
4. Menentukan peran:
   - **Driver:** menulis kode.
   - **Navigator:** mengarahkan logika, struktur, dan memastikan kode sesuai arsitektur.
5. Mengimplementasikan satu **ViewModel** bersama.
6. Melakukan pergantian peran setiap 15 menit.
7. Melakukan code review singkat.
8. Commit hasil kerja ke GitHub.
9. Mendokumentasikan hasil sesi pada file `PAIR_SESSION.md`.

---

## 3. Flowchart Refactoring God Widget ke MVVM

Flowchart ini digunakan untuk mengubah kode Flutter yang masih bercampur dalam satu widget besar atau God Widget menjadi pola MVVM tanpa merusak fungsionalitas yang sudah ada.

```mermaid
flowchart TD
    A[Mulai Refactoring God Widget] --> B[Backup project atau buat branch baru di GitHub]
    B --> C[Jalankan aplikasi dan catat fungsi yang sudah berjalan]
    C --> D[Identifikasi logika yang bercampur di Widget]

    D --> E{Jenis logika apa yang ditemukan?}
    E -->|Data dan entity| F[Pindahkan ke Model]
    E -->|State UI dan validasi| G[Pindahkan ke ViewModel]
    E -->|Tampilan dan input pengguna| H[Pertahankan di View]
    E -->|API atau database| I[Pindahkan ke Service/Repository]

    F --> J[Buat folder models]
    G --> K[Buat folder viewmodels]
    H --> L[Rapikan widget agar hanya fokus pada UI]
    I --> M[Buat folder services atau repositories]

    J --> N[Hubungkan ViewModel dengan Model/Service]
    K --> N
    M --> N

    N --> O[Tambahkan ChangeNotifier dan notifyListeners]
    O --> P[Hubungkan View dengan Provider/Consumer]
    P --> Q[Jalankan aplikasi]

    Q --> R{Apakah fitur masih berjalan?}
    R -->|Tidak| S[Rollback bagian yang error atau cek commit terakhir]
    S --> T[Perbaiki secara bertahap]
    T --> Q

    R -->|Ya| U[Lakukan pengujian manual fitur utama]
    U --> V[Hapus kode lama yang sudah tidak dipakai]
    V --> W[Commit refactoring ke GitHub]
    W --> X[Dokumentasikan perubahan dan risiko]
    X --> Y[Selesai]
```

### Prosedur Refactoring Aman

| Tahap | Langkah | Risiko | Cara Mengurangi Risiko |
|---|---|---|---|
| 1 | Membuat branch baru sebelum refactoring | Perubahan merusak kode utama | Gunakan Git branch agar bisa rollback. |
| 2 | Menjalankan aplikasi sebelum refactoring | Tidak tahu kondisi awal aplikasi | Catat fitur yang sudah berjalan. |
| 3 | Mengidentifikasi God Widget | Salah memindahkan logika | Pisahkan logika UI, state, data, dan API. |
| 4 | Membuat Model | Struktur data tidak konsisten | Samakan field dengan data yang sudah dipakai. |
| 5 | Membuat ViewModel | State tidak ter-update | Gunakan `ChangeNotifier` dan `notifyListeners()`. |
| 6 | Menghubungkan Provider | View tidak menerima state | Pastikan provider dipasang di level widget yang benar. |
| 7 | Refactor View | UI berubah atau rusak | Ubah sedikit demi sedikit, jangan sekaligus. |
| 8 | Pengujian manual | Ada fitur yang terlewat | Uji fitur utama: load data, input, validasi, error state. |
| 9 | Commit perubahan | Sulit melacak perubahan | Commit per tahap dengan pesan jelas. |
| 10 | Dokumentasi | Alasan refactoring tidak jelas | Tulis perubahan di README atau catatan refactoring. |

---

## 4. Contoh Struktur Folder MVVM Setelah Refactoring

```text
lib/
├── models/
│   └── product_model.dart
├── viewmodels/
│   └── product_viewmodel.dart
├── views/
│   └── product_page.dart
├── services/
│   └── product_service.dart
└── main.dart
```

### Fungsi Setiap Folder

| Folder | Fungsi |
|---|---|
| `models/` | Menyimpan struktur data atau entity aplikasi. |
| `viewmodels/` | Mengelola state, validasi, dan logika presentasi. |
| `views/` | Menampilkan UI dan menerima input pengguna. |
| `services/` | Mengambil data dari API, database, atau sumber data lain. |

---

## 5. Kesimpulan

Diagram ini menjelaskan tiga aktivitas algoritma pada Pertemuan 13. Pertama, flowchart evaluasi arsitektur membantu developer memilih MVC, MVVM, atau Clean Architecture berdasarkan skala tim, kompleksitas domain, testability, dan timeline. Kedua, flowchart pair programming menjelaskan proses kolaborasi virtual menggunakan VS Code Live Share mulai dari pembagian peran hingga dokumentasi di GitHub. Ketiga, flowchart refactoring menjelaskan cara aman mengubah God Widget menjadi MVVM tanpa merusak fungsi aplikasi yang sudah ada.

Dengan adanya diagram ini, proses pemilihan arsitektur, kolaborasi pengembangan, dan refactoring dapat dilakukan lebih sistematis, terdokumentasi, dan mudah dipahami.

---

## 6. Referensi

- Modul Ajar Mobile Programming Lanjutan Pertemuan 13, Universitas Negeri Padang. Topik: Design Patterns: MVC, MVVM, dan Clean Architecture di Flutter.
- Flutter Documentation. State Management. https://docs.flutter.dev/data-and-backend/state-mgmt
- Pub.dev. Provider Package. https://pub.dev/packages/provider
- Pub.dev. GetIt Package. https://pub.dev/packages/get_it
- BLoC Library Documentation. https://bloclibrary.dev
- Riverpod Documentation. https://riverpod.dev
