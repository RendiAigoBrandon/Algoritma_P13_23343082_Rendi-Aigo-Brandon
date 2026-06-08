## Aktivitas Algoritma - Flowchart Evaluasi Arsitektur, Pair Programming, dan Refactoring

### Identitas

| Keterangan         | Isi                                                           |
| ------------------ | ------------------------------------------------------------- |
| Nama               | Rendi Aigo Brandon                                            |
| NIM                | 23343082                                                      |
| Mata Kuliah        | Mobile Programming Lanjutan                                   |
| Pertemuan          | 13                                                            |
| Topik              | Design Patterns: MVC, MVVM, dan Clean Architecture di Flutter |
| Format Dokumentasi | GitHub README.md                                              |

---

## Daftar Isi

1. [Pendahuluan](#pendahuluan)
2. [Algoritma Evaluasi Arsitektur untuk Proyek Baru](#1-algoritma-evaluasi-arsitektur-untuk-proyek-baru)
3. [Urutan Langkah Pair Programming Virtual Menggunakan VS Code Live Share](#2-urutan-langkah-pair-programming-virtual-menggunakan-vs-code-live-share)
4. [Prosedur Refactoring dari God Widget ke MVVM](#3-prosedur-refactoring-dari-god-widget-ke-mvvm)
5. [Kesimpulan](#kesimpulan)

---

## Pendahuluan

Dalam pengembangan aplikasi Flutter, pemilihan arsitektur sangat memengaruhi kualitas kode, kemudahan pengujian, kecepatan pengembangan, dan kemampuan aplikasi untuk berkembang di masa depan. Arsitektur seperti MVC, MVVM, dan Clean Architecture memiliki karakteristik masing-masing. Karena itu, developer perlu memiliki algoritma atau langkah sistematis untuk menentukan arsitektur yang tepat berdasarkan kondisi proyek.

Dokumentasi ini membahas tiga bagian utama. Pertama, algoritma evaluasi arsitektur untuk proyek baru dalam bentuk flowchart. Kedua, langkah pair programming virtual menggunakan VS Code Live Share. Ketiga, prosedur refactoring aman dari kode tanpa pola arsitektur atau God Widget menjadi MVVM tanpa merusak fungsionalitas aplikasi.

---

# 1. Algoritma Evaluasi Arsitektur untuk Proyek Baru

## 1.1 Tujuan Evaluasi Arsitektur

Tujuan evaluasi arsitektur adalah membantu tim menentukan pola arsitektur yang paling sesuai dengan kebutuhan proyek. Pemilihan arsitektur tidak boleh hanya mengikuti tren, tetapi harus mempertimbangkan ukuran tim, kompleksitas domain bisnis, kebutuhan pengujian, timeline, dan kemampuan pemeliharaan kode.

Arsitektur yang terlalu sederhana dapat membuat proyek sulit dipelihara ketika fitur bertambah. Sebaliknya, arsitektur yang terlalu kompleks dapat memperlambat pengembangan, terutama untuk proyek kecil atau MVP. Oleh karena itu, diperlukan algoritma keputusan agar pemilihan arsitektur lebih objektif.

---

## 1.2 Faktor yang Dievaluasi

| No | Faktor Evaluasi            | Pertanyaan Utama                                 | Dampak terhadap Arsitektur                                            |
| -- | -------------------------- | ------------------------------------------------ | --------------------------------------------------------------------- |
| 1  | Skala Tim                  | Berapa jumlah developer yang terlibat?           | Semakin besar tim, semakin dibutuhkan batas tanggung jawab yang jelas |
| 2  | Kompleksitas Domain Bisnis | Apakah fitur memiliki aturan bisnis kompleks?    | Domain kompleks membutuhkan pemisahan layer yang lebih kuat           |
| 3  | Kebutuhan Testability      | Apakah fitur harus mudah diuji dengan unit test? | Testability tinggi membutuhkan pemisahan logika dari UI               |
| 4  | Timeline Proyek            | Apakah deadline sangat ketat?                    | Timeline pendek dapat menggunakan arsitektur lebih sederhana          |
| 5  | Skalabilitas Fitur         | Apakah fitur akan berkembang besar?              | Fitur yang terus bertambah cocok memakai MVVM atau Clean Architecture |
| 6  | Maintainability            | Apakah aplikasi akan dipelihara jangka panjang?  | Proyek jangka panjang butuh struktur kode yang rapi dan konsisten     |

---

## 1.3 Pilihan Arsitektur Berdasarkan Kondisi

| Kondisi Proyek                                             | Arsitektur yang Disarankan         | Alasan                                                                           |
| ---------------------------------------------------------- | ---------------------------------- | -------------------------------------------------------------------------------- |
| Proyek kecil, 1–2 developer, fitur sederhana               | MVC atau MVVM sederhana            | Cepat dibuat, minim boilerplate, mudah dipahami                                  |
| Proyek menengah, 3–6 developer, fitur mulai kompleks       | MVVM dengan Provider/Riverpod      | Memisahkan View dan ViewModel, cukup rapi, mudah diuji                           |
| Proyek besar, 7+ developer, banyak fitur dan domain bisnis | Clean Architecture + BLoC/Riverpod | Layer jelas, testability tinggi, cocok untuk tim besar                           |
| Proyek enterprise, fintech, e-commerce besar               | Clean Architecture + BLoC          | Struktur kuat, cocok untuk fitur kompleks dan jangka panjang                     |
| MVP dengan deadline sangat ketat                           | MVVM sederhana                     | Lebih cepat dari Clean Architecture, tetapi tetap lebih rapi daripada God Widget |

---

## 1.4 Algoritma Evaluasi Arsitektur

Langkah evaluasi arsitektur:

1. Identifikasi skala tim.
2. Estimasi kompleksitas domain bisnis.
3. Tentukan kebutuhan testability.
4. Evaluasi timeline proyek.
5. Pilih arsitektur yang sesuai.
6. Dokumentasikan alasan pemilihan.
7. Terapkan struktur folder awal.
8. Review keputusan arsitektur ketika fitur bertambah.

---

## 1.5 Flowchart Evaluasi Arsitektur

```mermaid
flowchart TD
    A[Mulai Evaluasi Proyek Baru] --> B[Identifikasi Skala Tim]

    B --> C{Jumlah Developer?}
    C -->|1-2 Developer| D[Tim Kecil]
    C -->|3-6 Developer| E[Tim Menengah]
    C -->|7+ Developer| F[Tim Besar]

    D --> G{Kompleksitas Domain?}
    G -->|Rendah| H[MVC atau MVVM Sederhana]
    G -->|Sedang| I[MVVM dengan Provider]

    E --> J{Kompleksitas Domain?}
    J -->|Rendah-Sedang| K[MVVM dengan Provider atau Riverpod]
    J -->|Tinggi| L[Clean Architecture Sederhana]

    F --> M{Domain Bisnis Kompleks?}
    M -->|Ya| N[Clean Architecture + BLoC]
    M -->|Tidak| O[MVVM Modular atau Clean Architecture Ringan]

    H --> P{Kebutuhan Testability Tinggi?}
    I --> P
    K --> P
    L --> P
    N --> P
    O --> P

    P -->|Ya| Q[Pastikan Logika Dipisah dari UI]
    P -->|Tidak| R[Gunakan Struktur Minimal yang Tetap Rapi]

    Q --> S{Timeline Ketat?}
    R --> S

    S -->|Ya| T[Pilih Arsitektur Paling Sederhana yang Masih Memenuhi Kebutuhan]
    S -->|Tidak| U[Pilih Arsitektur yang Lebih Skalabel dan Mudah Diuji]

    T --> V[Dokumentasikan Alasan Pemilihan]
    U --> V

    V --> W[Tentukan Struktur Folder Awal]
    W --> X[Tentukan State Management]
    X --> Y[Review Keputusan Saat Fitur Bertambah]
    Y --> Z[Selesai]
```

---

## 1.6 Contoh Keputusan Arsitektur

Misalnya tim akan membuat aplikasi katalog produk untuk UMKM. Tim terdiri dari 3 developer, fitur utama adalah login, daftar produk, detail produk, keranjang, dan checkout sederhana. Domain bisnis tidak terlalu kompleks, tetapi aplikasi perlu mudah dikembangkan.

Berdasarkan algoritma di atas, arsitektur yang cocok adalah **MVVM dengan Provider/Riverpod**. Alasannya, jumlah tim termasuk menengah, fitur tidak terlalu kompleks, dan timeline pengembangan biasanya cukup singkat. MVVM sudah cukup untuk memisahkan tampilan dari logika presentasi tanpa boilerplate yang terlalu banyak.

Namun, jika aplikasi berkembang menjadi e-commerce besar dengan pembayaran, voucher, stok barang, laporan transaksi, role admin, dan integrasi API pihak ketiga, maka arsitektur dapat ditingkatkan menjadi **Clean Architecture + BLoC**.

---

# 2. Urutan Langkah Pair Programming Virtual Menggunakan VS Code Live Share

## 2.1 Pengertian Pair Programming

Pair programming adalah teknik pengembangan perangkat lunak yang dilakukan oleh dua developer secara bersama-sama. Satu orang bertindak sebagai **driver**, yaitu orang yang menulis kode. Satu orang lainnya bertindak sebagai **navigator**, yaitu orang yang mengarahkan, mengecek logika, memberi masukan, dan membantu mendeteksi kesalahan.

Dalam konteks virtual, pair programming dapat dilakukan menggunakan **VS Code Live Share**. Fitur ini memungkinkan dua developer mengerjakan kode secara real-time dari lokasi berbeda.

---

## 2.2 Peran dalam Pair Programming

| Peran        | Tanggung Jawab                                                                                  |
| ------------ | ----------------------------------------------------------------------------------------------- |
| Driver       | Menulis kode, menjalankan aplikasi, memperbaiki error teknis                                    |
| Navigator    | Membaca alur kode, memberi arahan, mengecek struktur, menjaga agar kode tetap sesuai arsitektur |
| Reviewer     | Melakukan pengecekan akhir setelah sesi implementasi                                            |
| Dokumentator | Mencatat keputusan teknis, tantangan, dan hasil sesi di GitHub                                  |

Dalam satu sesi, driver dan navigator dapat bertukar peran setiap 15–20 menit agar keduanya aktif berkontribusi.

---

## 2.3 Target Implementasi Pair Programming

Fitur yang diimplementasikan dalam sesi ini adalah satu **ViewModel** sederhana untuk fitur daftar produk menggunakan pola MVVM.

Target file:

```txt
lib/
├── models/
│   └── product_model.dart
├── repositories/
│   └── product_repository.dart
├── viewmodels/
│   └── product_viewmodel.dart
└── views/
    └── product_list_view.dart
```

Fokus implementasi:

1. Membuat `ProductModel`.
2. Membuat `ProductRepository`.
3. Membuat `ProductViewModel`.
4. Mengatur state loading, success, dan error.
5. Melakukan review singkat.
6. Mendokumentasikan hasil sesi ke GitHub.

---

## 2.4 Langkah-Langkah Pair Programming Virtual

### Langkah 1: Persiapan Sebelum Live Share

Sebelum sesi dimulai, tim perlu melakukan persiapan:

1. Pastikan kedua developer sudah menginstal VS Code.
2. Pastikan extension **Live Share** sudah terpasang.
3. Pastikan project Flutter sudah dapat dijalankan.
4. Pastikan repository GitHub sudah dibuat.
5. Tentukan fitur yang akan dikerjakan.
6. Tentukan waktu sesi, misalnya 60 menit.
7. Tentukan siapa driver pertama dan navigator pertama.

Output dari tahap ini adalah project siap dibuka dan tim sudah mengetahui tugas masing-masing.

---

### Langkah 2: Membuka Sesi VS Code Live Share

Langkah membuka sesi Live Share:

1. Driver membuka project Flutter di VS Code.
2. Driver klik menu **Live Share**.
3. Driver memilih **Start Collaboration Session**.
4. VS Code akan menghasilkan link undangan.
5. Driver membagikan link kepada navigator melalui Discord, Slack, WhatsApp, atau LMS.
6. Navigator membuka link dan bergabung ke sesi.
7. Driver memastikan navigator dapat melihat file project.
8. Driver dan navigator menyepakati file yang akan dikerjakan.

Risiko pada tahap ini adalah navigator tidak dapat masuk karena belum login atau extension belum aktif. Solusinya adalah memastikan akun GitHub/Microsoft sudah tersambung dan extension Live Share sudah terpasang.

---

### Langkah 3: Menentukan Driver dan Navigator

Pembagian peran awal:

| Waktu       | Driver      | Navigator   | Fokus                           |
| ----------- | ----------- | ----------- | ------------------------------- |
| 0–15 menit  | Developer A | Developer B | Membuat model dan repository    |
| 15–30 menit | Developer B | Developer A | Membuat ViewModel               |
| 30–45 menit | Developer A | Developer B | Menghubungkan ViewModel ke View |
| 45–60 menit | Developer B | Developer A | Code review dan dokumentasi     |

Aturan kerja:

1. Driver hanya menulis kode berdasarkan arahan bersama.
2. Navigator fokus memeriksa struktur dan logika.
3. Jika ada perbedaan pendapat, diskusi dilakukan singkat.
4. Keputusan teknis dicatat di README atau issue GitHub.
5. Setelah 15 menit, peran ditukar.

---

### Langkah 4: Mengimplementasikan ProductModel

File:

```txt
lib/models/product_model.dart
```

Contoh kode:

```dart
class ProductModel {
  final String id;
  final String name;
  final double price;

  ProductModel({
    required this.id,
    required this.name,
    required this.price,
  });

  factory ProductModel.fromJson(Map<String, dynamic> json) {
    return ProductModel(
      id: json['id'].toString(),
      name: json['name'] ?? '',
      price: (json['price'] as num).toDouble(),
    );
  }
}
```

Tanggung jawab file ini adalah merepresentasikan data produk yang akan ditampilkan pada UI.

---

### Langkah 5: Mengimplementasikan ProductRepository

File:

```txt
lib/repositories/product_repository.dart
```

Contoh kode:

```dart
import '../models/product_model.dart';

class ProductRepository {
  Future<List<ProductModel>> getProducts() async {
    await Future.delayed(const Duration(seconds: 1));

    return [
      ProductModel(id: '1', name: 'Laptop', price: 12000000),
      ProductModel(id: '2', name: 'Mouse', price: 250000),
      ProductModel(id: '3', name: 'Keyboard', price: 500000),
    ];
  }
}
```

Repository bertanggung jawab menyediakan data untuk ViewModel. Pada contoh ini, data masih berupa dummy, tetapi dalam proyek nyata repository dapat mengambil data dari API atau database lokal.

---

### Langkah 6: Mengimplementasikan ProductViewModel

File:

```txt
lib/viewmodels/product_viewmodel.dart
```

Contoh kode:

```dart
import 'package:flutter/foundation.dart';
import '../models/product_model.dart';
import '../repositories/product_repository.dart';

enum ProductViewState {
  idle,
  loading,
  success,
  error,
}

class ProductViewModel extends ChangeNotifier {
  final ProductRepository repository;

  ProductViewModel({required this.repository});

  ProductViewState _state = ProductViewState.idle;
  List<ProductModel> _products = [];
  String _errorMessage = '';

  ProductViewState get state => _state;
  List<ProductModel> get products => _products;
  String get errorMessage => _errorMessage;

  Future<void> loadProducts() async {
    _state = ProductViewState.loading;
    notifyListeners();

    try {
      _products = await repository.getProducts();
      _state = ProductViewState.success;
    } catch (e) {
      _errorMessage = 'Gagal memuat data produk';
      _state = ProductViewState.error;
    }

    notifyListeners();
  }
}
```

ViewModel bertanggung jawab mengatur state dan menyediakan data untuk View. ViewModel tidak boleh mengatur layout UI secara langsung.

---

### Langkah 7: Menghubungkan ViewModel ke View

File:

```txt
lib/views/product_list_view.dart
```

Contoh alur UI:

1. View memanggil `loadProducts()`.
2. Ketika state `loading`, UI menampilkan loading indicator.
3. Ketika state `success`, UI menampilkan daftar produk.
4. Ketika state `error`, UI menampilkan pesan error.

Contoh kode sederhana:

```dart
import 'package:flutter/material.dart';
import 'package:provider/provider.dart';
import '../viewmodels/product_viewmodel.dart';

class ProductListView extends StatelessWidget {
  const ProductListView({super.key});

  @override
  Widget build(BuildContext context) {
    return ChangeNotifierProvider(
      create: (_) => ProductViewModel(
        repository: context.read(),
      )..loadProducts(),
      child: Scaffold(
        appBar: AppBar(
          title: const Text('Daftar Produk'),
        ),
        body: Consumer<ProductViewModel>(
          builder: (context, viewModel, child) {
            if (viewModel.state == ProductViewState.loading) {
              return const Center(child: CircularProgressIndicator());
            }

            if (viewModel.state == ProductViewState.error) {
              return Center(child: Text(viewModel.errorMessage));
            }

            if (viewModel.state == ProductViewState.success) {
              return ListView.builder(
                itemCount: viewModel.products.length,
                itemBuilder: (context, index) {
                  final product = viewModel.products[index];

                  return ListTile(
                    title: Text(product.name),
                    trailing: Text('Rp ${product.price}'),
                  );
                },
              );
            }

            return const SizedBox();
          },
        ),
      ),
    );
  }
}
```

---

### Langkah 8: Melakukan Code Review Singkat

Checklist code review:

| No | Aspek Review             | Pertanyaan                                                       |
| -- | ------------------------ | ---------------------------------------------------------------- |
| 1  | Struktur Folder          | Apakah file sudah berada di folder yang tepat?                   |
| 2  | Pemisahan Tanggung Jawab | Apakah View hanya menampilkan UI?                                |
| 3  | ViewModel                | Apakah ViewModel hanya mengelola state dan memanggil repository? |
| 4  | Repository               | Apakah repository menjadi sumber data bagi ViewModel?            |
| 5  | Error Handling           | Apakah error sudah ditangani?                                    |
| 6  | Readability              | Apakah nama variabel dan fungsi mudah dipahami?                  |
| 7  | Testability              | Apakah ViewModel bisa diuji tanpa menjalankan UI?                |

Hasil review dicatat di GitHub, misalnya dalam file `PAIR_SESSION.md`.

---

### Langkah 9: Mendokumentasikan Hasil Sesi di GitHub

Buat file:

```txt
PAIR_SESSION.md
```

Isi dokumentasi:

```md
# Pair Programming Session

## Fitur yang Dikerjakan
Daftar Produk dengan pola MVVM.

## Peserta
- Driver 1: Nama Developer A
- Navigator 1: Nama Developer B
- Driver 2: Nama Developer B
- Navigator 2: Nama Developer A

## Keputusan Arsitektur
Pola yang digunakan adalah MVVM karena fitur masih sederhana, tetapi tetap membutuhkan pemisahan antara tampilan dan logika state.

## File yang Dibuat
- product_model.dart
- product_repository.dart
- product_viewmodel.dart
- product_list_view.dart

## Tantangan
Tantangan utama adalah memastikan View tidak berisi logika bisnis dan ViewModel tidak bergantung langsung pada UI.

## Pembelajaran
Pair programming membantu mempercepat deteksi error, memperjelas pembagian tugas, dan meningkatkan kualitas kode melalui diskusi langsung.
```

---

## 2.5 Flowchart Pair Programming

```mermaid
flowchart TD
    A[Mulai Sesi Pair Programming] --> B[Persiapan Project Flutter]
    B --> C[Driver membuka VS Code]
    C --> D[Driver memulai Live Share]
    D --> E[Navigator bergabung melalui link]
    E --> F[Tentukan Driver dan Navigator]
    F --> G[Implementasi ProductModel]
    G --> H[Implementasi ProductRepository]
    H --> I[Tukar Peran]
    I --> J[Implementasi ProductViewModel]
    J --> K[Hubungkan ViewModel ke View]
    K --> L[Code Review Singkat]
    L --> M{Ada masalah?}
    M -->|Ya| N[Perbaiki kode]
    N --> L
    M -->|Tidak| O[Commit ke GitHub]
    O --> P[Buat dokumentasi PAIR_SESSION.md]
    P --> Q[Selesai]
```

---

# 3. Prosedur Refactoring dari God Widget ke MVVM

## 3.1 Pengertian God Widget

God Widget adalah kondisi ketika satu widget memiliki terlalu banyak tanggung jawab. Biasanya dalam satu file terdapat:

1. Kode UI.
2. State aplikasi.
3. Validasi input.
4. Pemanggilan API.
5. Parsing data.
6. Error handling.
7. Navigasi.
8. Logika bisnis.

God Widget membuat kode sulit dibaca, sulit diuji, dan sulit dikembangkan. Ketika fitur bertambah, perubahan kecil dapat menyebabkan bug di bagian lain. Oleh karena itu, God Widget perlu di-refactor menjadi struktur yang lebih rapi seperti MVVM.

---

## 3.2 Tujuan Refactoring ke MVVM

Tujuan refactoring dari God Widget ke MVVM adalah:

1. Memisahkan UI dari logika bisnis.
2. Memindahkan state ke ViewModel.
3. Memindahkan data access ke Repository.
4. Membuat kode lebih mudah diuji.
5. Mengurangi ketergantungan antarbagian kode.
6. Menjaga fungsionalitas lama tetap berjalan.
7. Memudahkan pengembangan fitur berikutnya.

---

## 3.3 Struktur Awal God Widget

Contoh masalah pada God Widget:

```dart
class ProductPage extends StatefulWidget {
  const ProductPage({super.key});

  @override
  State<ProductPage> createState() => _ProductPageState();
}

class _ProductPageState extends State<ProductPage> {
  bool isLoading = false;
  String errorMessage = '';
  List products = [];

  Future<void> fetchProducts() async {
    setState(() {
      isLoading = true;
    });

    try {
      // Simulasi API call
      await Future.delayed(const Duration(seconds: 1));

      products = [
        {'id': '1', 'name': 'Laptop', 'price': 12000000},
        {'id': '2', 'name': 'Mouse', 'price': 250000},
      ];
    } catch (e) {
      errorMessage = 'Gagal memuat data';
    }

    setState(() {
      isLoading = false;
    });
  }

  @override
  void initState() {
    super.initState();
    fetchProducts();
  }

  @override
  Widget build(BuildContext context) {
    if (isLoading) {
      return const Center(child: CircularProgressIndicator());
    }

    if (errorMessage.isNotEmpty) {
      return Center(child: Text(errorMessage));
    }

    return ListView.builder(
      itemCount: products.length,
      itemBuilder: (context, index) {
        final product = products[index];

        return ListTile(
          title: Text(product['name']),
          trailing: Text('Rp ${product['price']}'),
        );
      },
    );
  }
}
```

Masalah pada kode di atas:

| Masalah                                   | Dampak                              |
| ----------------------------------------- | ----------------------------------- |
| UI dan logika data bercampur              | Sulit dibaca dan dipelihara         |
| API call berada di widget                 | Sulit diuji                         |
| State dikelola langsung dengan `setState` | Rentan error ketika fitur bertambah |
| Data masih berupa Map                     | Tidak type-safe                     |
| Tidak ada Repository                      | Sumber data sulit diganti           |
| Error handling sederhana                  | Sulit dikembangkan                  |

---

## 3.4 Target Struktur MVVM

Setelah refactoring, struktur folder menjadi:

```txt
lib/
├── models/
│   └── product_model.dart
├── repositories/
│   └── product_repository.dart
├── viewmodels/
│   └── product_viewmodel.dart
├── views/
│   └── product_page.dart
└── widgets/
    ├── product_card.dart
    ├── loading_widget.dart
    └── error_message_widget.dart
```

---

## 3.5 Langkah-Langkah Refactoring Aman

### Langkah 1: Buat Backup atau Branch Baru

Sebelum refactoring, buat branch baru agar kode utama tetap aman.

```bash
git checkout -b refactor/product-page-to-mvvm
```

Tujuan:

1. Menjaga kode utama tetap stabil.
2. Memudahkan rollback jika refactoring gagal.
3. Memisahkan perubahan refactoring dari fitur lain.

Risiko:

| Risiko                                      | Solusi                               |
| ------------------------------------------- | ------------------------------------ |
| Perubahan merusak fitur yang sudah berjalan | Gunakan branch terpisah              |
| Sulit mengembalikan kode lama               | Commit kode awal sebelum refactoring |

---

### Langkah 2: Catat Perilaku Lama Sebelum Diubah

Sebelum mengubah struktur kode, catat bagaimana fitur bekerja.

Checklist perilaku lama:

1. Halaman menampilkan loading saat data dimuat.
2. Halaman menampilkan daftar produk jika data berhasil.
3. Halaman menampilkan pesan error jika gagal.
4. Data produk berisi nama dan harga.
5. Data dimuat saat halaman pertama kali dibuka.

Risiko:

| Risiko                       | Solusi                                     |
| ---------------------------- | ------------------------------------------ |
| Fitur berubah tanpa disadari | Buat checklist perilaku lama               |
| Ada behavior yang hilang     | Bandingkan sebelum dan sesudah refactoring |

---

### Langkah 3: Ekstrak Model dari Map

Buat file:

```txt
lib/models/product_model.dart
```

Kode:

```dart
class ProductModel {
  final String id;
  final String name;
  final double price;

  ProductModel({
    required this.id,
    required this.name,
    required this.price,
  });

  factory ProductModel.fromMap(Map<String, dynamic> map) {
    return ProductModel(
      id: map['id'].toString(),
      name: map['name'] ?? '',
      price: (map['price'] as num).toDouble(),
    );
  }
}
```

Tujuan:

1. Mengubah data dari Map menjadi object yang lebih aman.
2. Membuat data lebih mudah dibaca.
3. Menghindari error karena salah menulis key Map.

Risiko:

| Risiko             | Solusi                               |
| ------------------ | ------------------------------------ |
| Parsing data salah | Uji dengan data dummy                |
| Field tidak sesuai | Cocokkan nama field dengan data lama |

---

### Langkah 4: Pindahkan Pengambilan Data ke Repository

Buat file:

```txt
lib/repositories/product_repository.dart
```

Kode:

```dart
import '../models/product_model.dart';

class ProductRepository {
  Future<List<ProductModel>> getProducts() async {
    await Future.delayed(const Duration(seconds: 1));

    final data = [
      {'id': '1', 'name': 'Laptop', 'price': 12000000},
      {'id': '2', 'name': 'Mouse', 'price': 250000},
    ];

    return data.map((item) => ProductModel.fromMap(item)).toList();
  }
}
```

Tujuan:

1. Memindahkan sumber data keluar dari widget.
2. Membuat data access lebih mudah diganti.
3. Membuat View tidak bergantung langsung pada API.

Risiko:

| Risiko                                   | Solusi                                         |
| ---------------------------------------- | ---------------------------------------------- |
| Data tidak muncul setelah dipindah       | Bandingkan output repository dengan data lama  |
| Repository terlalu banyak tanggung jawab | Pisahkan API service jika fitur makin kompleks |

---

### Langkah 5: Buat ViewModel untuk Mengelola State

Buat file:

```txt
lib/viewmodels/product_viewmodel.dart
```

Kode:

```dart
import 'package:flutter/foundation.dart';
import '../models/product_model.dart';
import '../repositories/product_repository.dart';

enum ProductState {
  idle,
  loading,
  success,
  error,
}

class ProductViewModel extends ChangeNotifier {
  final ProductRepository repository;

  ProductViewModel({required this.repository});

  ProductState _state = ProductState.idle;
  List<ProductModel> _products = [];
  String _errorMessage = '';

  ProductState get state => _state;
  List<ProductModel> get products => _products;
  String get errorMessage => _errorMessage;

  Future<void> loadProducts() async {
    _state = ProductState.loading;
    notifyListeners();

    try {
      _products = await repository.getProducts();
      _state = ProductState.success;
    } catch (e) {
      _errorMessage = 'Gagal memuat data produk';
      _state = ProductState.error;
    }

    notifyListeners();
  }
}
```

Tujuan:

1. Memindahkan state dari widget ke ViewModel.
2. Mengurangi penggunaan `setState`.
3. Membuat logika lebih mudah diuji.
4. Memisahkan logika presentasi dari tampilan.

Risiko:

| Risiko                  | Solusi                                 |
| ----------------------- | -------------------------------------- |
| UI tidak update         | Pastikan `notifyListeners()` dipanggil |
| State tidak konsisten   | Gunakan enum state yang jelas          |
| ViewModel terlalu besar | Pisahkan berdasarkan fitur             |

---

### Langkah 6: Ubah View agar Menggunakan ViewModel

File:

```txt
lib/views/product_page.dart
```

Kode:

```dart
import 'package:flutter/material.dart';
import 'package:provider/provider.dart';
import '../repositories/product_repository.dart';
import '../viewmodels/product_viewmodel.dart';
import '../widgets/product_card.dart';
import '../widgets/loading_widget.dart';
import '../widgets/error_message_widget.dart';

class ProductPage extends StatelessWidget {
  const ProductPage({super.key});

  @override
  Widget build(BuildContext context) {
    return ChangeNotifierProvider(
      create: (_) => ProductViewModel(
        repository: ProductRepository(),
      )..loadProducts(),
      child: Scaffold(
        appBar: AppBar(
          title: const Text('Daftar Produk'),
        ),
        body: Consumer<ProductViewModel>(
          builder: (context, viewModel, child) {
            if (viewModel.state == ProductState.loading) {
              return const LoadingWidget();
            }

            if (viewModel.state == ProductState.error) {
              return ErrorMessageWidget(
                message: viewModel.errorMessage,
              );
            }

            if (viewModel.state == ProductState.success) {
              return ListView.builder(
                itemCount: viewModel.products.length,
                itemBuilder: (context, index) {
                  final product = viewModel.products[index];

                  return ProductCard(product: product);
                },
              );
            }

            return const SizedBox();
          },
        ),
      ),
    );
  }
}
```

Tujuan:

1. View hanya menampilkan UI.
2. View tidak lagi mengatur pengambilan data.
3. View tidak menyimpan logika bisnis.
4. UI berubah berdasarkan state dari ViewModel.

Risiko:

| Risiko                                   | Solusi                                            |
| ---------------------------------------- | ------------------------------------------------- |
| Provider belum ditambahkan ke dependency | Tambahkan package provider di pubspec.yaml        |
| Context error                            | Pastikan penggunaan Provider sesuai posisi widget |
| UI berbeda dari sebelumnya               | Bandingkan tampilan lama dan baru                 |

---

### Langkah 7: Ekstrak Widget Kecil

Buat widget agar UI lebih rapi.

File:

```txt
lib/widgets/product_card.dart
```

Kode:

```dart
import 'package:flutter/material.dart';
import '../models/product_model.dart';

class ProductCard extends StatelessWidget {
  final ProductModel product;

  const ProductCard({
    super.key,
    required this.product,
  });

  @override
  Widget build(BuildContext context) {
    return ListTile(
      title: Text(product.name),
      trailing: Text('Rp ${product.price}'),
    );
  }
}
```

File:

```txt
lib/widgets/loading_widget.dart
```

Kode:

```dart
import 'package:flutter/material.dart';

class LoadingWidget extends StatelessWidget {
  const LoadingWidget({super.key});

  @override
  Widget build(BuildContext context) {
    return const Center(
      child: CircularProgressIndicator(),
    );
  }
}
```

File:

```txt
lib/widgets/error_message_widget.dart
```

Kode:

```dart
import 'package:flutter/material.dart';

class ErrorMessageWidget extends StatelessWidget {
  final String message;

  const ErrorMessageWidget({
    super.key,
    required this.message,
  });

  @override
  Widget build(BuildContext context) {
    return Center(
      child: Text(message),
    );
  }
}
```

Tujuan:

1. Mengurangi panjang file View.
2. Membuat widget dapat digunakan ulang.
3. Membuat kode lebih mudah dibaca.

Risiko:

| Risiko                      | Solusi                                              |
| --------------------------- | --------------------------------------------------- |
| Terlalu banyak widget kecil | Ekstrak hanya bagian yang jelas dan digunakan ulang |
| Import menjadi berantakan   | Susun folder widgets dengan rapi                    |

---

### Langkah 8: Uji Fungsionalitas Setelah Refactoring

Checklist pengujian:

| No | Skenario                       | Hasil yang Diharapkan    |
| -- | ------------------------------ | ------------------------ |
| 1  | Halaman dibuka                 | Loading muncul           |
| 2  | Data berhasil dimuat           | Daftar produk tampil     |
| 3  | Data gagal dimuat              | Pesan error tampil       |
| 4  | Produk memiliki nama dan harga | Data tampil sesuai       |
| 5  | UI tidak crash                 | Aplikasi berjalan normal |

Risiko:

| Risiko                 | Solusi                                         |
| ---------------------- | ---------------------------------------------- |
| Fitur lama rusak       | Bandingkan dengan checklist perilaku lama      |
| Error tidak tertangkap | Tambahkan try-catch di ViewModel               |
| UI tidak update        | Pastikan Consumer membaca ViewModel yang benar |

---

### Langkah 9: Tambahkan Unit Test untuk ViewModel

Contoh file:

```txt
test/viewmodels/product_viewmodel_test.dart
```

Contoh skenario test:

1. State awal adalah `idle`.
2. Ketika `loadProducts()` dipanggil, state berubah menjadi `loading`.
3. Jika data berhasil, state menjadi `success`.
4. Jika data gagal, state menjadi `error`.

Tujuan:

1. Memastikan logika ViewModel berjalan benar.
2. Mengurangi risiko bug saat refactoring lanjutan.
3. Membuktikan bahwa MVVM lebih mudah diuji daripada God Widget.

---

### Langkah 10: Commit dan Dokumentasikan Perubahan

Setelah refactoring berhasil, lakukan commit.

```bash
git add .
git commit -m "Refactor product page from God Widget to MVVM"
```

Dokumentasikan perubahan di README:

```md
## Refactoring Notes

Perubahan yang dilakukan:
- Memindahkan data produk ke ProductModel.
- Memindahkan pengambilan data ke ProductRepository.
- Memindahkan state ke ProductViewModel.
- Mengubah ProductPage agar hanya menampilkan UI.
- Mengekstrak widget ProductCard, LoadingWidget, dan ErrorMessageWidget.

Alasan:
Refactoring dilakukan untuk memisahkan tanggung jawab, meningkatkan testability, dan mengurangi kompleksitas widget.
```

---

## 3.6 Flowchart Refactoring God Widget ke MVVM

```mermaid
flowchart TD
    A[Mulai Refactoring] --> B[Buat branch baru]
    B --> C[Catat perilaku lama fitur]
    C --> D[Identifikasi bagian dalam God Widget]
    D --> E[Pisahkan data menjadi Model]
    E --> F[Pindahkan data access ke Repository]
    F --> G[Buat ViewModel untuk state dan logic]
    G --> H[Ubah View agar memakai ViewModel]
    H --> I[Ekstrak widget kecil]
    I --> J[Jalankan aplikasi]
    J --> K{Fitur masih berjalan?}
    K -->|Tidak| L[Perbaiki error berdasarkan checklist]
    L --> J
    K -->|Ya| M[Tambahkan test untuk ViewModel]
    M --> N[Code review]
    N --> O[Commit perubahan]
    O --> P[Dokumentasikan hasil refactoring]
    P --> Q[Selesai]
```

---

## 3.7 Ringkasan Risiko Refactoring

| Tahap                | Risiko                   | Cara Mengurangi Risiko                     |
| -------------------- | ------------------------ | ------------------------------------------ |
| Membuat branch       | Lupa menyimpan kode awal | Commit kode awal sebelum refactoring       |
| Ekstrak model        | Field data tidak sesuai  | Cocokkan struktur data lama                |
| Pindah ke repository | Data tidak muncul        | Uji output repository                      |
| Buat ViewModel       | State tidak berubah      | Pastikan `notifyListeners()` dipanggil     |
| Ubah View            | UI tidak update          | Gunakan Consumer/Provider dengan benar     |
| Ekstrak widget       | Tampilan berubah         | Bandingkan UI sebelum dan sesudah          |
| Testing              | Bug tidak terdeteksi     | Buat skenario berhasil, gagal, dan loading |
| Commit               | Perubahan sulit dilacak  | Gunakan pesan commit yang jelas            |

---

## 3.8 Hasil Akhir yang Diharapkan

Setelah proses refactoring selesai, hasil yang diharapkan adalah:

1. Widget menjadi lebih pendek dan fokus pada tampilan.
2. Logika pengambilan data dipindahkan ke repository.
3. State aplikasi dipindahkan ke ViewModel.
4. Data produk menggunakan model yang lebih aman.
5. Fitur tetap berjalan seperti sebelum refactoring.
6. Kode lebih mudah diuji.
7. Struktur proyek lebih rapi.
8. Developer lain lebih mudah memahami alur kode.

---

## Kesimpulan

Berdasarkan aktivitas algoritma ini, dapat disimpulkan bahwa pemilihan arsitektur dan proses refactoring harus dilakukan secara sistematis. Evaluasi arsitektur perlu mempertimbangkan skala tim, kompleksitas domain bisnis, kebutuhan testability, dan timeline proyek. Untuk proyek kecil, MVC atau MVVM sederhana dapat digunakan. Untuk proyek menengah, MVVM dengan Provider atau Riverpod lebih sesuai. Untuk proyek besar dan kompleks, Clean Architecture + BLoC lebih tepat karena memiliki pemisahan tanggung jawab yang lebih jelas.

Pair programming virtual menggunakan VS Code Live Share membantu tim bekerja secara kolaboratif meskipun berada di lokasi berbeda. Dengan pembagian peran driver dan navigator, proses implementasi menjadi lebih terarah, kesalahan lebih cepat ditemukan, dan kualitas kode meningkat melalui diskusi langsung.

Refactoring dari God Widget ke MVVM harus dilakukan secara bertahap agar tidak merusak fungsionalitas lama. Langkah aman dimulai dari membuat branch, mencatat perilaku lama, memisahkan model, repository, ViewModel, View, hingga melakukan testing dan dokumentasi. Dengan pendekatan ini, kode Flutter menjadi lebih rapi, mudah diuji, mudah dipelihara, dan lebih siap dikembangkan untuk fitur berikutnya.
