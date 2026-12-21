# Character Manager — Section TP8: Implementasi GUI dan Analisis MVC (Java Visual SIH-6406)

## 1. Informasi Tugas

- **Nama:** Sola Gratia Hutasoit
- **NIM:** 253303621286
- **Kelas:** Pagi B
- **Program Studi:** Sistem Informasi
- **Mata Kuliah:** Java Visual
- **Tugas:** TP8 / AP10 — Implementasi GUI dan Analisis MVC

## 2. Deskripsi Proyek

Character Manager adalah program berbasis Java yang digunakan untuk mengelola kumpulan objek karakter. Pada TP8, proyek dikembangkan dari program berbasis console menjadi aplikasi Graphical User Interface (GUI) menggunakan Java Swing.

Program ini menerapkan konsep Object-Oriented Programming (OOP), pemisahan Model dan View, serta pemrograman event-driven. Data karakter dikelola oleh `CharacterManager`, sedangkan `MainWindow` bertanggung jawab menampilkan daftar karakter dan statistik rata-rata level.

## 3. Fitur Program

### A. Implementasi GUI

- Jendela utama menggunakan `JFrame` (`MainWindow extends JFrame`) di package `view`, berjudul `Character Manager v0.3`, berukuran 600 x 400.
- Data karakter ditampilkan **dinamis** dengan perulangan `for` yang membuat satu `JLabel` per karakter, bukan label yang ditulis satu per satu.
- `MainWindow` menerima daftar karakter lewat constructor.
- `Main.java` menjalankan GUI memakai `SwingUtilities.invokeLater()`.

### B. Perluasan Data Karakter

Jumlah karakter ditambah dari tiga menjadi lima. Dua karakter baru:

| Karakter | Tipe | Level | Alasan pemilihan |
|---|---|---|---|
| Bima | WARRIOR | 7 | Level tertinggi di daftar, sehingga pengaruhnya pada rata-rata level terlihat jelas. Tipe WARRIOR dipilih agar daftar punya dua karakter dengan tipe yang sama dan level berbeda (Arjuna Lv.5 dan Bima Lv.7). |
| Luna | MAGE | 5 | Level menengah yang sama dengan Arjuna dan menjadi MAGE kedua bersama Merlin, sehingga data lebih bervariasi dan rata-rata naik dari 4,00 menjadi 4,80. |

Penambahan dilakukan di `Main.java` lewat `addCharacter()` milik `CharacterManager`.

### C. Mini-Challenge: Statistik Rata-rata Level

`MainWindow` menambahkan `JLabel` "Rata-rata Level" di bawah daftar karakter. Program menjumlahkan level seluruh karakter, membaginya dengan jumlah karakter (aman jika daftar kosong), lalu memformat hasilnya dua desimal dengan tanda koma.

- Sebelum penambahan: 3 karakter, rata-rata level 4,00.
- Sesudah penambahan: 5 karakter, rata-rata level 4,80.

## 4. Struktur Folder

```
TP3_Sola/  (branch tp8)
├── .vscode/
│   └── settings.json
├── README.md
├── Screenshot/
│   ├── Sebelum.png
│   └── Sesudah.png
└── src/
    ├── Main.java
    └── com/unpri/charactermanager/
        ├── model/
        │   ├── Character.java
        │   ├── CharacterManager.java
        │   └── CharacterType.java
        └── view/
            └── MainWindow.java
```

## 5. Konsep GUI, OOP, dan MVC yang Diterapkan

### A. JFrame dan JPanel

`MainWindow` mewarisi `JFrame` sehingga menjadi jendela utama aplikasi. `JPanel` dengan `BoxLayout` menjadi wadah yang menyusun komponen dari atas ke bawah.

### B. JLabel dan Tampilan Dinamis

`JLabel` menampilkan judul, informasi setiap karakter, dan statistik rata-rata level. Perulangan `for` membuat satu label untuk setiap objek karakter, sehingga penambahan karakter tidak memerlukan penulisan label manual.

### C. Aliran Data dan Prinsip MVC

Aliran data dimulai dari `Main.java`, yang membuat objek `CharacterManager` dan menambahkan karakter melalui `addCharacter()`. Selanjutnya, daftar karakter diperoleh melalui `getAllCharacters()` dan diberikan kepada `MainWindow` melalui constructor. `MainWindow` menampilkan data secara dinamis memakai `JLabel` dan menghitung rata-rata level untuk ditampilkan. Alur ini menunjukkan pemisahan tanggung jawab antara pengelolaan data pada Model (`Character`, `CharacterManager`, `CharacterType`) dan penyajian informasi pada View (`MainWindow`), sesuai prinsip dasar MVC.

### D. Event Dispatch Thread

`SwingUtilities.invokeLater()` menjadwalkan pembuatan dan penampilan GUI pada Event Dispatch Thread (EDT), sehingga operasi antarmuka Swing dijalankan pada thread yang sesuai.

## 6. Dokumentasi Screenshot Output

### Screenshot 1 — Sebelum Perubahan Data

![Output sebelum penambahan karakter](Screenshot/Sebelum.png)

Aplikasi dengan tiga karakter awal (Arjuna, Merlin, Athena). Rata-rata level: 4,00.

### Screenshot 2 — Sesudah Perubahan Data (5 karakter + statistik)

![Output sesudah penambahan karakter](Screenshot/Sesudah.png)

Aplikasi setelah penambahan Bima dan Luna, sehingga menjadi lima karakter. Rata-rata level berubah menjadi 4,80, yang membuktikan statistik ikut berubah ketika data diubah.

## 7. Google Docs — Bagian D

Analisis GUI dan MVC, minimal 500 kata dengan kata-kata sendiri, membahas:

1. Perbedaan program sekuensial (console) dan event-driven (GUI) beserta analogi sehari-hari.
2. Alasan GUI Swing dijalankan lewat `SwingUtilities.invokeLater()` dan risiko jika diabaikan.
3. Identifikasi kesalahan dan perbaikan kode Swing yang menyebabkan jendela tidak muncul.
4. Relasi *is-a* pada `MainWindow extends JFrame` dan *has-a* pada `CharacterManager` yang memiliki `ArrayList`.
5. Penempatan proses mengambil data dari `CharacterManager` lalu menampilkannya ke `JLabel` berdasarkan prinsip MVC.

**Link Google Docs Bagian D:** [Analisis GUI dan MVC (TP8)](https://docs.google.com/document/d/18RHBzT30HZFWkxn-mPbZDtSBxyVVRqAcSK6tWVO_w68/edit?usp=sharing)

## 8. Teknologi

- Bahasa pemrograman: Java (JDK 17)
- IDE: Visual Studio Code
- GUI framework: Java Swing (`JFrame`, `JPanel`, `JLabel`, `BoxLayout`)
- Struktur data: `ArrayList`
- Konsep: OOP, MVC, event-driven programming

## 9. Kesimpulan

Pada TP8, Character Manager dikembangkan dari program console menjadi aplikasi GUI dengan Java Swing. Aplikasi menampilkan data karakter secara dinamis dan menyediakan statistik rata-rata level yang dihitung dari data yang tersedia. Penambahan dua karakter baru membuktikan tampilan menyesuaikan jumlah data tanpa membuat label secara manual, sedangkan `SwingUtilities.invokeLater()` memastikan GUI berjalan di Event Dispatch Thread.