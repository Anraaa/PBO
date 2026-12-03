# Pertemuan 10: Polymorphism (Polimorfisme)

> Penjelasan sederhana untuk sesi asistensi PBO, dirangkum dari slide `Week 10 -  Polymorphism.pptx`.
> Semua contoh kode ditulis dalam Java dan sudah diuji di Java 22 (kompatibel dengan Java 17 ke atas dan NetBeans).

**Prasyarat:** inheritance (`extends`, `@Override`, superclass & subclass) dari Pertemuan 8-9.

---

## Tujuan pertemuan

Setelah sesi ini, mahasiswa diharapkan bisa:

1. Memahami konsep polimorfisme dengan bahasa sederhana.
2. Mengimplementasikan polimorfisme ke dalam project Java (NetBeans).

---

## 1. Apa itu Polymorphism?

Secara harfiah, *polymorphism* berasal dari dua kata: **poly** (banyak) dan **morph** (bentuk).

Kalau dibahasakan secara sederhana:

> **Polymorphism adalah kemampuan satu nama method atau satu tipe induk yang sama untuk menghasilkan perilaku yang berbeda-beda, tergantung objek aslinya.**

### Analogi sehari-hari

Bayangkan **satu orang** yang sama, tapi berada di situasi berbeda:

- Di rumah, dia berperan sebagai **anggota keluarga / orang tua**.
- Di supermarket, dia berperan sebagai **pembeli**.
- Di kantor atau ruang rapat, dia berperan sebagai **karyawan / rekan kerja**.
- Saat mengantar paket, dia berperan sebagai **pengirim**.

Orangnya tetap satu, tetapi cara dia bertindak berubah sesuai perannya. Di PBO, itulah polymorphism: **satu panggilan yang sama, responnya bisa berbeda-beda**.

### Contoh yang sebenarnya sudah sering kamu pakai

Tanpa sadar, kita sudah sering melihat konsep ini di `System.out.println(...)`:

```java
System.out.println("Halo");   // cetak teks
System.out.println(42);       // cetak angka
System.out.println(true);     // cetak boolean
```

Nama method-nya sama (`println`), tetapi dia bisa menerima berbagai tipe data dan mencetak masing-masing dengan caranya sendiri.

---

## 2. Contoh kode (sesuai slide)

Di Java, polymorphism paling sering dipakai bersama **inheritance** dan **method overriding**.

Bayangkan ada superclass `Animal` dengan method `animalSound()`. Lalu ada dua subclass: `Cat` dan `Tiger`. Keduanya mewarisi `Animal`, tapi masing-masing punya suara sendiri.

Simpan sebagai `Main.java`:

```java
class Animal {
    public void animalSound() {
        System.out.println("The animal makes a sound");
    }
}

class Cat extends Animal {
    @Override
    public void animalSound() {
        System.out.println("The cat says: meow meow");
    }
}

class Tiger extends Animal {
    @Override
    public void animalSound() {
        System.out.println("The tiger says: auw auw");
    }
}

public class Main {
    public static void main(String[] args) {
        Animal myAnimal = new Animal();
        Animal myCat = new Cat();
        Animal myTiger = new Tiger();

        myAnimal.animalSound();
        myCat.animalSound();
        myTiger.animalSound();
    }
}
```

Output:

```
The animal makes a sound
The cat says: meow meow
The tiger says: auw auw
```

### Bagian penting yang perlu diperhatikan

Lihat tiga baris deklarasi variabel di `main`:

```java
Animal myAnimal = new Animal();
Animal myCat = new Cat();
Animal myTiger = new Tiger();
```

1. **Semua variabel bertipe `Animal`** (tipe induk/superclass), bukan `Cat` atau `Tiger`.
2. **Objek aslinya berbeda-beda** (`new Animal()`, `new Cat()`, `new Tiger()`).
3. Saat `myCat.animalSound()` dipanggil, Java tidak asal menjalankan versi `Animal`, melainkan melihat **objek aslinya saat program berjalan (*runtime*)** lalu memanggil versi milik `Cat`. Mekanisme ini disebut **dynamic binding** (pengikatan dinamis).

> **Catatan NetBeans / multi-file:** Kalau di NetBeans kamu memecah `Animal`, `Cat`, `Tiger`, dan `Main` ke file `.java` terpisah dalam satu package, setiap class boleh diberi `public`. Kalau digabung dalam satu file `Main.java`, cukup `Main` saja yang memakai `public`. Anotasi `@Override` opsional secara sintaks, tapi sangat disarankan supaya compiler langsung memberi tahu kalau nama method salah ketik.

---

## 3. Kenapa ini berguna? (Satu kode untuk banyak tipe)

Kekuatan polymorphism baru terasa ketika objek-objek berbeda dikumpulkan dalam **satu tipe umum**, misalnya array:

```java
Animal[] daftarHewan = {
    new Animal(),
    new Cat(),
    new Tiger()
};

for (Animal hewan : daftarHewan) {
    hewan.animalSound();
}
```

Output:

```
The animal makes a sound
The cat says: meow meow
The tiger says: auw auw
```

Satu loop `for`, satu perintah `hewan.animalSound()`, tapi hasilnya otomatis mengikuti jenis hewannya. Kalau besok kamu menambah `class Bird extends Animal`, bagian `for` di atas **tidak perlu diubah sama sekali**.

---

## 4. Sekilas dua bentuk Polymorphism di Java

Supaya nyambung dengan materi Pertemuan 8-9:

| Bentuk | Cara kerja | Kapan ditentukan | Contoh |
|---|---|---|---|
| **Overloading** *(compile-time)* | Nama method sama, parameter berbeda | Saat compile | `System.out.println(...)` |
| **Overriding** *(runtime)* | Subclass menimpa method induk dengan signature sama | Saat program berjalan (*dynamic binding*) | `Animal`, `Cat`, `Tiger` (`animalSound()`) |

Fokus utama pertemuan 10 adalah **runtime polymorphism** lewat inheritance + overriding.

---

## 5. Perbedaan Inheritance dan Polymorphism

Keduanya saling terkait, tapi fungsinya beda:

| Aspek | Inheritance (Pewarisan) | Polymorphism (Polimorfisme) |
|---|---|---|
| Fokus | **Berbagi** atribut & method dari induk ke anak | **Menjalankan** satu nama method/tipe dengan perilaku berbeda |
| Kata kunci utama | `extends` | `@Override` + variabel bertipe superclass |
| Pertanyaan yang dijawab | "Class ini turunan dari apa?" | "Objek ini merespons aksi yang sama dengan cara apa?" |

Singkatnya: **inheritance** membangun hubungan induk-anak dan membantu *code reuse*; **polymorphism** memanfaatkan hubungan itu agar satu panggilan bisa punya banyak bentuk perilaku.

---

## 6. Kelebihan dan kekurangan

### Kelebihan

- **Code reuse lebih baik:** objek dari class berbeda bisa diperlakukan sebagai satu tipe induk yang sama.
- **Lebih rapi dan mudah dirawat:** mengurangi kode berulang dan `if-else` panjang untuk mengecek jenis objek.
- **Mendukung *dynamic binding*:** method yang tepat dipilih otomatis saat runtime berdasarkan objek sebenarnya.
- **Mudah menulis kode generik:** satu array atau satu method bisa menangani berbagai subclass sekaligus.

### Kekurangan

- **Alur program bisa lebih sulit dilacak** kalau hierarki class sudah besar dan rumit (harus cek objek aslinya apa saat runtime).
- **Ada sedikit tambahan biaya performa** saat runtime karena Java harus menentukan method mana yang dipanggil secara dinamis.

---

## 7. Tugas / Demo Program (Slide 17)

Implementasikan **polymorphism** ke dalam project Java yang sudah kamu buat masing-masing (di NetBeans).

Checklist minimal supaya implementasimu sudah benar-benar memakai polymorphism:

- [ ] Ada minimal **1 superclass** dan **2 subclass** yang terhubung lewat `extends`.
- [ ] Ada minimal **1 method** di superclass yang di-**override** di masing-masing subclass dengan perilaku berbeda.
- [ ] Di `main`, objek subclass disimpan dalam variabel atau array bertipe **superclass** (misalnya `Induk x = new Anak();`), lalu method-nya dipanggil dari sana.

---

## 8. Tes diri singkat

1. `Animal a = new Cat();` lalu dipanggil `a.animalSound();` — method milik siapa yang jalan? *(Milik `Cat`, karena objek aslinya `Cat` dan ditentukan saat runtime.)*
2. Kalau `Cat` tidak meng-override `animalSound()`, apa yang terjadi saat `myCat.animalSound()` dipanggil? *(Tetap jalan, memakai versi default dari `Animal`.)*
3. Apa bedanya *inheritance* dan *polymorphism* dalam satu kalimat? *(Inheritance mewariskan sifat/method dari induk ke anak; polymorphism memungkinkan satu nama method yang sama berperilaku beda di tiap objek.)*
4. Kenapa `Animal[] daftar = { new Cat(), new Tiger() };` bisa dicampur dalam satu array? *(Karena `Cat` dan `Tiger` sama-sama turunan `Animal`.)*
