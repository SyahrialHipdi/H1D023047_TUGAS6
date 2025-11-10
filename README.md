# NIM_Tugas6 - Form Data Mahasiswa

Aplikasi Flutter sederhana untuk input dan menampilkan data mahasiswa yang terdiri dari nama, NIM, dan tahun lahir.

## Struktur Projek

```
lib/
├── main.dart
└── ui/
    ├── form_data.dart
    └── tampil_data.dart
```

## Penjelasan Proses Passing Data

### 1. **Form Input (form_data.dart)**

File `form_data.dart` berisi form untuk menginput data mahasiswa. Form ini memiliki tiga field:
- **Nama**: Text field untuk nama lengkap
- **NIM**: Text field untuk Nomor Induk Mahasiswa
- **Tahun Lahir**: Text field untuk tahun lahir (format angka)

#### Cara Kerja Form:
1. Menggunakan `TextEditingController` untuk setiap field input
   ```dart
   final _namaController = TextEditingController();
   final _nimController = TextEditingController();
   final _tahunLahirController = TextEditingController();
   ```

2. Form validation menggunakan `GlobalKey<FormState>` untuk memvalidasi input sebelum data dikirim
   ```dart
   final _formKey = GlobalKey<FormState>();
   ```

3. Ketika tombol "Kirim Data" ditekan, method `_submitForm()` akan:
   - Memvalidasi semua field menggunakan `_formKey.currentState!.validate()`
   - Jika valid, data akan di-passing ke halaman tampil data menggunakan `Navigator.push()`

### 2. **Proses Passing Data**

Data dipassing dari `FormDataPage` ke `TampilDataPage` menggunakan **Navigator dengan Named Constructor Parameters**:

```dart
Navigator.push(
  context,
  MaterialPageRoute(
    builder: (context) => TampilDataPage(
      nama: _namaController.text,
      nim: _nimController.text,
      tahunLahir: _tahunLahirController.text,
    ),
  ),
);
```

#### Metode Passing Data:
- **Constructor Parameters**: Data dikirim melalui constructor `TampilDataPage`
- **MaterialPageRoute**: Menggunakan `MaterialPageRoute` untuk navigasi dengan animasi default
- **Named Parameters**: Data dikirim sebagai named parameters (`nama`, `nim`, `tahunLahir`)

### 3. **Tampilan Data (tampil_data.dart)**

File `tampil_data.dart` menerima data yang dikirim dari form dan menampilkannya dalam format yang menarik.

#### Cara Menerima Data:
```dart
class TampilDataPage extends StatelessWidget {
  final String nama;
  final String nim;
  final String tahunLahir;

  const TampilDataPage({
    super.key,
    required this.nama,
    required this.nim,
    required this.tahunLahir,
  });
  // ...
}
```

#### Fitur Tambahan:
- **Perhitungan Umur**: Umur dihitung secara otomatis berdasarkan tahun lahir
  ```dart
  int _calculateAge() {
    final birthYear = int.tryParse(tahunLahir) ?? 0;
    final currentYear = DateTime.now().year;
    return currentYear - birthYear;
  }
  ```

- **Tampilan Visual**: Data ditampilkan dengan card yang menarik, icon untuk setiap field, dan gradient background

### 4. **Alur Lengkap Passing Data**

```
1. User mengisi form di FormDataPage
   ↓
2. User menekan tombol "Kirim Data"
   ↓
3. Form divalidasi (_formKey.currentState!.validate())
   ↓
4. Jika valid, Navigator.push() dipanggil
   ↓
5. Data (nama, nim, tahunLahir) dikirim melalui constructor TampilDataPage
   ↓
6. TampilDataPage menerima data sebagai final variables
   ↓
7. Data ditampilkan di UI dengan format yang menarik
   ↓
8. User dapat kembali ke form dengan menekan tombol "Kembali ke Form"
   ↓
9. Navigator.pop() mengembalikan ke halaman form
```

## Teknologi yang Digunakan

- **Flutter**: Framework untuk pengembangan aplikasi mobile
- **Material Design 3**: Design system untuk UI
- **Navigator**: Untuk navigasi antar halaman
- **TextEditingController**: Untuk mengelola input text
- **Form Validation**: Untuk validasi input user

## Cara Menjalankan

1. Pastikan Flutter sudah terinstall
2. Buka terminal di folder proyek
3. Jalankan `flutter pub get` untuk menginstall dependencies
4. Jalankan `flutter run` untuk menjalankan aplikasi

## Fitur

- ✅ Form input dengan validation
- ✅ Passing data antar halaman
- ✅ Tampilan data yang menarik
- ✅ Perhitungan umur otomatis
- ✅ UI/UX yang modern dengan gradient dan card design
- ✅ Responsive design

## Catatan Penting

- Data hanya disimpan dalam memory (tidak ada persistent storage)
- Setelah aplikasi ditutup, data akan hilang
- Untuk menyimpan data permanen, bisa menggunakan SharedPreferences, SQLite, atau Firebase
