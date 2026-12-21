# Character Manager — TP5 Method & Manipulasi Object (Java Visual SIH-6406)

## 1. Informasi Tugas

- **Nama:** Sola Gratia Hutasoit
- **NIM:** 253303621286
- **Kelas:** Pagi B
- **Program Studi:** Sistem Informasi
- **Mata Kuliah:** Java Visual
- **Tugas:** TP5 / AP6 — Method & Manipulasi Object (Praktik)

## 2. Deskripsi Proyek

Character Manager adalah program berbasis Java yang digunakan untuk mengelola kumpulan objek karakter. Proyek ini menerapkan konsep Object-Oriented Programming (OOP), seperti class, object, constructor, encapsulation, method, enum, reference, dan defensive copy.

Pada TP5, program dikembangkan dengan fitur pengelolaan karakter (`CharacterManager`), analisis data karakter, serta eksperimen untuk memahami perbedaan reference dan object.

## 3. Fitur Program

### A. Pengelolaan Karakter (CRUD)

- `addCharacter()` menambahkan karakter baru dan **menolak nama duplikat** serta input `null`.
- `findByName()` mencari karakter berdasarkan nama.
- `removeCharacter()` menghapus karakter berdasarkan nama.
- `getAllCharacters()` menampilkan daftar karakter dan mengembalikan **salinan** (bukan referensi list asli).
- `getTotalCharacters()` menghitung total karakter.
- `Character.equals()` membandingkan karakter berdasarkan **nama**.

### B. Mini Challenge

- `getAverageLevel()` menghitung rata-rata level karakter. Jika list kosong, method mengembalikan `0.0` sehingga tidak terjadi pembagian dengan nol.
- `findByType(CharacterType type)` mengembalikan `ArrayList` baru berisi semua karakter bertipe tersebut. Parameter `null` ditolak dengan `IllegalArgumentException`.
- Kedua method diuji di `Main.java` dengan output yang jelas.

### C. Fitur Analitik Rancangan Sendiri — `countByType()`

```java
public int countByType(CharacterType type)
```

Method ini menghitung jumlah karakter berdasarkan tipe tertentu (WARRIOR, MAGE, ARCHER, atau HEALER) dan mengembalikan bilangan bulat (`int`). Method dilengkapi **Javadoc** di dalam kode.

**Cara kerja:**

1. Memvalidasi parameter agar tidak `null`.
2. Menginisialisasi `count` dengan `0`.
3. Mengulang seluruh karakter di `characterList`.
4. Membandingkan tipe karakter dengan parameter `type` menggunakan `==`.
5. Menambah `count` jika sesuai, lalu mengembalikan hasilnya.

**Contoh:** `manager.countByType(CharacterType.MAGE)` mengembalikan `2` jika ada dua karakter bertipe MAGE.

**Rasional pemilihan fitur dan desain:**

- **Berguna:** pengguna dapat mengetahui jumlah karakter tiap tipe tanpa menghitung manual.
- **Encapsulation:** penghitungan dilakukan di dalam `CharacterManager`, dan yang dikembalikan hanya `int`, tidak mengekspos `ArrayList` internal.
- **Reusability:** satu method untuk semua tipe, tanpa method terpisah per tipe.
- **Validasi:** parameter `null` ditolak dengan `IllegalArgumentException`.
- **Efisiensi:** satu kali perulangan terhadap daftar karakter.

## 4. Struktur Folder

```
TP3_Sola/  (branch tp5)
├── .vscode/
│   └── settings.json
├── README.md
├── Screenshot/
│   ├── TP5_CRUD.png
│   ├── TP5_Fitur_Baru.png
│   └── TP5_Eksperimen_Reference.png
└── src/
    ├── Main.java
    └── com/unpri/charactermanager/model/
        ├── Character.java
        ├── CharacterManager.java
        └── CharacterType.java
```

## 5. Konsep OOP yang Diterapkan

- **Encapsulation:** data karakter dikelola lewat class dan method sehingga akses dan perubahan data dapat dikontrol.
- **Composition:** `CharacterManager` memiliki daftar objek `Character` dalam `ArrayList`.
- **Enum:** `CharacterType` menentukan tipe karakter (WARRIOR, MAGE, ARCHER, HEALER).
- **Reference dan Object:** dua variabel dapat menunjuk objek yang sama; perubahan lewat salah satu terlihat di yang lain.
- **Defensive Copy:** `getAllCharacters()` mengembalikan `new ArrayList<>(characterList)` agar daftar internal tidak bisa diubah dari luar. Salinan ini bersifat shallow copy: objek `Character` di dalamnya tetap sama.
- **Static:** `totalCharacterCreated` bersifat `static` agar menjadi penghitung bersama seluruh objek `Character`. Tanpa `static`, tiap objek memiliki penghitungnya sendiri sehingga total tidak dapat dihitung.
- **Equals:** `equals()` di `Character` membandingkan nama, karena `equals()` bawaan `Object` hanya membandingkan identitas objek sehingga tidak cocok untuk memeriksa duplikat nama.

## 6. Dokumentasi Screenshot Output

### Screenshot 1 — TP5 CRUD

![Output CRUD TP5](Screenshot/TP5_CRUD.png)

Menunjukkan penambahan karakter, validasi nama duplikat, pencarian, penghapusan, dan daftar karakter setelah penghapusan.

### Screenshot 2 — TP5 Fitur Baru

![Output Fitur Baru](Screenshot/TP5_Fitur_Baru.png)

Menunjukkan rata-rata level, pencarian berdasarkan tipe, penghitungan jumlah karakter berdasarkan tipe, dan pengujian karakter duplikat.

### Screenshot 3 — TP5 Eksperimen Reference

![Output Eksperimen Reference](Screenshot/TP5_Eksperimen_Reference.png)

Menunjukkan pengujian `equals()`, operator `==`, perubahan level melalui reference, defensive copy, dan total objek yang dibuat.

## 7. Google Docs — Bagian D

Analisis minimal 500 kata dengan kata-kata sendiri, membahas:

1. Perilaku `Character a = new Character(...); Character b = a; b.setLevel(8);`, nilai `a.getLevel()` dan `a == b`, serta cara membuat objek independen.
2. Analogi perbedaan reference dan primitive value.
3. Alasan `totalCharacterCreated` bersifat `static`.
4. Alasan `equals()` bawaan `Object` tidak cocok untuk cek duplikat nama, dan solusinya.
5. Risiko jika `getAllCharacters()` mengembalikan `ArrayList` asli.

**Link Google Docs Bagian D:** [Laporan TP5](https://docs.google.com/document/d/1xs0x4kYOwM1PLqvYKu5NX8363OZEmkpKEZ5AvmxM_fQ/edit?usp=sharing)

## 8. Cara Menjalankan

1. Buka folder proyek di Visual Studio Code (JDK 17).
2. Buka `src/Main.java`.
3. Jalankan dengan tombol **Run** dan periksa output di terminal.

## 9. Kesimpulan

Proyek TP5 menerapkan konsep OOP dan manipulasi objek dalam program Java. Penambahan `countByType()` memperluas kemampuan analisis karakter, sedangkan eksperimen reference, `equals()`, `static`, dan defensive copy membantu memahami pengelolaan objek dan perlindungan data internal.