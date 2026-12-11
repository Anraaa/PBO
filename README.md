# PBO

Materi dan catatan asistensi mata kuliah **Pemrograman Berorientasi Objek**.

Repositori ini berisi rangkuman konsep, contoh kode, slide, dan catatan praktikum yang dipakai saat sesi asistensi.

## Materi

| Pertemuan | Topik | Berkas |
|---|---|---|
| 8-9 | Pewarisan (inheritance) | [Modul lengkap](Pertemuan%208%20-%209/01-Pewarisan.md) · [Catatan istilah](Pertemuan%208%20-%209/Istilah-Pewarisan.md) · [Slide](Pertemuan%208%20-%209/Week%208-9%20-%20Inheritance%20%28Basic%20%20Detail%20%29.pptx) |
| 10 | Polymorphism (polimorfisme) | [Penjelasan sederhana](Pertemuan%2010/README.md) · [Slide](Pertemuan%2010/Week%2010%20-%20%20Polymorphism.pptx) |
| 11 | Exception handling | [Penjelasan sederhana](Pertemuan%2011/README.md) · [Latihan soal](Pertemuan%2011/Latihan-Exception.md) · [Slide](Pertemuan%2011/Week%2011%20-%20%20Exception%20Handling.pptx) |

Materi per pertemuan ditambahkan bertahap.

## Isi berkas

- **`Pertemuan 8 - 9/01-Pewarisan.md`** - modul utama pewarisan: penjelasan bahasa awam, tiga langkah ngoding (`extends`, `super`, `@Override`), perbandingan override vs overload, access modifier, dan komposisi sebagai pembanding pewarisan.
- **`Pertemuan 8 - 9/Istilah-Pewarisan.md`** - catatan cepat istilah penting dengan analogi, plus tes diri singkat.
- **`Pertemuan 8 - 9/Week 8-9 - Inheritance (Basic  Detail ).pptx`** - slide presentasi sesi pewarisan.
- **`Pertemuan 10/README.md`** - penjelasan sederhana polymorphism: analogi, contoh kode `Animal`/`Cat`/`Tiger`, *dynamic binding*, perbedaan dengan inheritance, kelebihan & kekurangan, serta checklist tugas demo.
- **`Pertemuan 10/Week 10 -  Polymorphism.pptx`** - slide presentasi sesi polymorphism.
- **`Pertemuan 11/README.md`** - penjelasan sederhana exception handling: hierarki `Throwable`, daftar exception umum, `try-catch`, *multi-catch*, `finally`, `throw` & `throws`, studi kasus input bilangan positif, kesalahan umum, serta checklist tugas demo.
- **`Pertemuan 11/Latihan-Exception.md`** - 5 soal latihan exception handling (tebak output, identifikasi exception, debugging, `throw`/`throws`, dan praktik ngoding).
- **`Pertemuan 11/Week 11 -  Exception Handling.pptx`** - slide presentasi sesi exception handling.

## Struktur

```
PBO/
├── README.md
├── Pertemuan 8 - 9/
│   ├── 01-Pewarisan.md
│   ├── Istilah-Pewarisan.md
│   └── Week 8-9 - Inheritance (Basic  Detail ).pptx
├── Pertemuan 10/
│   ├── README.md
│   └── Week 10 -  Polymorphism.pptx
└── Pertemuan 11/
    ├── README.md
    ├── Latihan-Exception.md
    └── Week 11 -  Exception Handling.pptx
```

## Menjalankan contoh

Semua contoh ditulis dalam **Java** dan diuji di Java 22 (kompatibel dengan Java 17 ke atas).

```bash
javac NamaFile.java
java NamaFile
```

Kalau satu folder berisi beberapa class dengan nama yang sama, kompilasi tiap langkah ke folder output terpisah:

```bash
javac -d out NamaFile.java
java -cp out NamaFile
```

## Rencana materi berikutnya

- Abstract class dan interface
- Standard Template Library / Java Collection
- Java GUI

## Catatan

- Materi ditujukan untuk keperluan asistensi dan belajar.
- Silakan pakai, modifikasi, dan sebarkan untuk pembelajaran.
