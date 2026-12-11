# Pertemuan 11: Exception Handling

> Penjelasan sederhana untuk sesi asistensi PBO, dirangkum dari slide `Week 11 -  Exception Handling.pptx`.
> Semua contoh kode ditulis dalam Java dan sudah diuji di Java 22 (kompatibel dengan Java 17 ke atas dan NetBeans).

**Prasyarat:** dasar Java (`Scanner`, array, perulangan `while`), pewarisan (Pertemuan 8-9), dan polymorphism (Pertemuan 10).

---

## Tujuan pertemuan

Setelah sesi ini, mahasiswa diharapkan bisa:

1. Memahami konsep dan jenis-jenis *exception* di Java.
2. Membuat dan mengimplementasikan *exception handling* (`try-catch`, *multi-catch*, `finally`, `throw`, `throws`) ke dalam project Java (NetBeans).

---

## 1. Apa itu Exception Handling?

Saat program berjalan, ada saja hal yang bisa bikin gagal: user memasukkan huruf padahal diminta angka, mengakses index array yang tidak ada, atau membagi bilangan dengan nol.

Kalau tidak ditangani, Java akan **langsung menghentikan program** (*crash*) dan menampilkan pesan error merah di console.

Contoh tanpa penanganan (`ExceptionHandling1.java`):

```java
import java.util.Scanner;

public class ExceptionHandling1 {
    public static void main(String[] args) {
        Scanner kbd = new Scanner(System.in);
        int[] data = {2, 4, 1, 5, 6}; // panjang 5 -> index valid: 0 sampai 4

        System.out.print("Masukkan satu index array : ");
        int index = kbd.nextInt();

        System.out.println("Data pada index " + index + " = " + data[index]);
    }
}
```

Kalau user mengetik `5`, program langsung mati:

```
Masukkan satu index array : 5
Exception in thread "main" java.lang.ArrayIndexOutOfBoundsException: Index 5 out of bounds for length 5
        at ExceptionHandling1.main(ExceptionHandling1.java:11)
```

> **Exception Handling adalah mekanisme untuk "menangkap" kesalahan saat program berjalan agar program tidak langsung berhenti mendadak, bisa memberi pesan yang jelas, atau meminta user mengulang input.**

---

## 2. Hierarki dan Jenis Exception

Di Java, semua kesalahan yang bisa dilempar merupakan turunan dari `Throwable`:

```text
Object
 └── Throwable
      ├── Error                -> masalah serius sistem/memori/hardware (tidak untuk ditangani di program)
      └── Exception            -> kesalahan yang bisa ditangani di program
           ├── RuntimeException  -> terjadi saat runtime (unchecked)
           └── Exception lain    -> wajib ditangani / dideklarasikan (checked, mis. IOException)
```

Perbedaan utamanya:

- **`Error`** — masalah berat di luar kendali kode kita (misalnya memori habis atau masalah perangkat keras). Tidak dimaksudkan untuk ditangkap dengan `try-catch`.
- **`Exception`** — objek kesalahan yang dibuat saat terjadi masalah pada program, dan **bisa kita tangani** supaya alur tetap terkendali.

### Daftar Exception yang sering ditemui

| Nama Exception | Kapan terjadi |
|---|---|
| `NullPointerException` | Mengakses method/field dari variabel objek yang masih `null` |
| `ArrayIndexOutOfBoundsException` | Mengakses index array di luar batas (mis. index `5` pada array berisi 5 data) |
| `InputMismatchException` | Input `Scanner` tidak sesuai tipe data (mis. mengetik `"satu"` saat diminta `nextInt()`) |
| `IllegalArgumentException` | Argumen yang dikirim ke method tidak sesuai aturan yang diharapkan |
| `NumberFormatException` | Gagal mengubah `String` menjadi angka (mis. `Integer.parseInt("abc")`) |
| `ArithmeticException` | Kesalahan operasi aritmatika, misalnya pembagian bilangan bulat dengan `0` |
| `IllegalStateException` | Memakai objek dalam kondisi tidak valid (mis. `Scanner` sudah ditutup tapi dipakai baca input lagi) |
| `IOException` | Kesalahan pada operasi berkas / file (input-output) |
| `ClassNotFoundException` | Class yang ingin dipanggil tidak ditemukan |

> **Catatan soal kesalahan sintaks:** Jika ada salah ketik sintaks seperti menulis `print[]` alih-alih `print()`, Java langsung menolaknya saat **compile** (*syntax error*) sebelum program sempat dijalankan.

---

## 3. Penanganan Exception (`try`, `catch`, `finally`)

### a. Dasar `try ... catch` + ulang input (`ExceptionHandling2.java`)

Taruh kode yang rawan error di dalam blok `try`, lalu tangani error-nya di blok `catch`. Digabung dengan `while (true)` dan `break` supaya user diminta mengulang sampai inputnya benar:

```java
import java.util.Scanner;

public class ExceptionHandling2 {
    public static void main(String[] args) {
        Scanner kbd = new Scanner(System.in);
        int[] data = {2, 4, 1, 5, 6};
        int index = 0;

        while (true) {
            try {
                System.out.print("Masukkan satu index array : ");
                index = kbd.nextInt();

                System.out.println("Data pada index " + index + " = " + data[index]);
                break; // keluar dari while kalau input valid
            } catch (ArrayIndexOutOfBoundsException e) {
                System.out.println("Index " + index + " data input tidak valid");
                System.out.println();
            }
        }
    }
}
```

Contoh jalan:

```
Masukkan satu index array : 5
Index 5 data input tidak valid

Masukkan satu index array : 1
Data pada index 1 = 4
```

### b. Multi-catch: menangani lebih dari satu jenis error (`ExceptionHandling3.java`)

Bagaimana kalau user mengetik `"satu"`? Itu bukan `ArrayIndexOutOfBoundsException`, melainkan `InputMismatchException`. Kita bisa memasang **lebih dari satu blok `catch`**:

```java
import java.util.InputMismatchException;
import java.util.Scanner;

public class ExceptionHandling3 {
    public static void main(String[] args) {
        Scanner kbd = new Scanner(System.in);
        int[] data = {2, 4, 1, 5, 6};
        int index = 0;

        while (true) {
            try {
                System.out.print("Masukkan satu index array : ");
                index = kbd.nextInt();

                System.out.println("Data pada index " + index + " = " + data[index]);
                break;
            } catch (ArrayIndexOutOfBoundsException e) {
                System.out.println("Index " + index + " data input tidak valid");
                System.out.println();
            } catch (InputMismatchException e) {
                System.out.println("Index harus berupa bilangan");
                System.out.println();
                kbd.nextLine(); // WAJIB: buang input salah dari buffer keyboard
            }
        }
    }
}
```

Output:

```
Masukkan satu index array : 5
Index 5 data input tidak valid

Masukkan satu index array : satu
Index harus berupa bilangan

Masukkan satu index array : 1
Data pada index 1 = 4
```

> **Jebakan umum `Scanner`:** Baris `kbd.nextLine();` di dalam `catch (InputMismatchException e)` sangat penting. Kalau dihapus, teks `"satu"` tidak pernah terbuang dari buffer sehingga `while (true)` akan berulang terus tanpa henti (*infinite loop*).

### c. Menangkap semua Exception dengan `catch (Exception e)` (`ExceptionHandling4.java`)

Karena semua exception adalah turunan dari class induk `Exception` (konsep **inheritance & polymorphism** dari pertemuan sebelumnya), satu blok `catch (Exception e)` bisa menangkap semua jenis exception sekaligus:

```java
import java.util.Scanner;

public class ExceptionHandling4 {
    public static void main(String[] args) {
        Scanner kbd = new Scanner(System.in);
        int[] data = {2, 4, 1, 5, 6};
        int index = 0;

        while (true) {
            try {
                System.out.print("Masukkan satu index array : ");
                index = kbd.nextInt();

                System.out.println("Data pada index " + index + " = " + data[index]);
                break;
            } catch (Exception e) {
                String namaKelas = e.getClass().getSimpleName();
                System.out.println();
                System.out.println("Nama kelas Exception : " + namaKelas);
                System.out.println("Pesan: " + e.getMessage());
                System.out.println();

                if (namaKelas.equals("InputMismatchException")) {
                    kbd.nextLine();
                }
            }
        }
    }
}
```

Dua method bawaan objek `e` yang sering dipakai:

- `e.getClass().getSimpleName()` — mengetahui nama class exception yang terjadi.
- `e.getMessage()` — mengambil pesan detail penyebab error (bisa bernilai `null` pada beberapa exception seperti `InputMismatchException`).

### d. Blok `finally` (`ExceptionHandling5.java`)

Blok `finally` bersifat opsional, tetapi jika ditulis, **isinya selalu dijalankan** — baik saat `try` sukses maupun saat masuk `catch`. Biasanya dipakai untuk bersih-bersih (misalnya menutup file atau koneksi).

```java
import java.util.Scanner;

public class ExceptionHandling5 {
    public static void main(String[] args) {
        Scanner kbd = new Scanner(System.in);
        int[] data = {2, 4, 1, 5, 6};
        int index = 0;

        try {
            System.out.print("Masukkan satu index array : ");
            index = kbd.nextInt();

            System.out.println("Data pada index " + index + " = " + data[index]);
            System.out.println("Tidak Terjadi Exception");
        } catch (Exception e) {
            System.out.println("Terjadi Exception");
        } finally {
            System.out.println("Bagian finally dijalankan");
        }
    }
}
```

- Jika input `1` (valid): tampil `Data pada index 1 = 4`, `Tidak Terjadi Exception`, lalu **`Bagian finally dijalankan`**.
- Jika input `5` atau `satu` (error): tampil `Terjadi Exception`, lalu **`Bagian finally dijalankan`**.

---

## 4. Melontarkan Exception Sendiri (`throw` dan `throws`)

Kadang Java tidak menganggap suatu input sebagai error, padahal menurut aturan bisnis kita itu salah — misalnya menghitung faktorial dari bilangan negatif (`-6`).

Kita bisa melempar exception sendiri menggunakan `throw`:

```java
throw new Exception("Pesan kesalahan di sini");
```

### a. Ditangani langsung di dalam method (`ExceptionHandlingThrow.java`)

```java
public class ExceptionHandlingThrow {
    public static void main(String[] args) {
        try {
            int n = -6;
            int hasil = faktorial(n);
            System.out.println(n + "! = " + hasil);
        } catch (Exception e) {
            System.out.println("Terjadi Exception di main()");
            System.out.println("Pesan : " + e.getMessage());
        }
    }

    public static int faktorial(int n) {
        int hasil = 0;
        try {
            if (n < 0) {
                throw new Exception("Argumen faktorial() harus berupa bilangan positif");
            }
            hasil = 1;
            for (int bil = 1; bil <= n; bil++) {
                hasil = hasil * bil;
            }
        } catch (Exception e) {
            System.out.println("Terjadi Exception di faktorial()");
            System.out.println("Pesan : " + e.getMessage());
        }
        return hasil;
    }
}
```

Output:

```
Terjadi Exception di faktorial()
Pesan : Argumen faktorial() harus berupa bilangan positif
-6! = 0
```

Perhatikan: karena exception sudah selesai ditangkap di dalam `faktorial()`, `main()` menganggap tidak terjadi apa-apa dan tetap mencetak `-6! = 0`.

### b. Diteruskan ke `main()` dengan `throws` dan `throw e;` (`ExceptionHandlingThrow2.java`)

Kalau kita ingin `main()` ikut tahu ada error (dan tidak mencetak `-6! = 0`), tambahkan **`throws Exception`** di header method dan lempar ulang **`throw e;`** di dalam `catch`:

```java
public class ExceptionHandlingThrow2 {
    public static void main(String[] args) {
        try {
            int n = -6;
            int hasil = faktorial(n);
            System.out.println(n + "! = " + hasil);
        } catch (Exception e) {
            System.out.println("Terjadi Exception di main()");
            System.out.println("Pesan : " + e.getMessage());
        }
    }

    public static int faktorial(int n) throws Exception {
        int hasil = 0;
        try {
            if (n < 0) {
                throw new Exception("Argumen faktorial() harus berupa bilangan positif");
            }
            hasil = 1;
            for (int bil = 1; bil <= n; bil++) {
                hasil = hasil * bil;
            }
        } catch (Exception e) {
            System.out.println("Terjadi Exception di faktorial()");
            System.out.println("Pesan : " + e.getMessage());
            throw e; // lempar kembali ke pemanggil (main)
        }
        return hasil;
    }
}
```

Output:

```
Terjadi Exception di faktorial()
Pesan : Argumen faktorial() harus berupa bilangan positif
Terjadi Exception di main()
Pesan : Argumen faktorial() harus berupa bilangan positif
```

### Bedanya `throw` vs `throws`

| Kata kunci | Letak | Fungsi |
|---|---|---|
| `throw` | Di dalam badan method | Benar-benar **melempar** satu objek exception saat itu juga (`throw new Exception(...)` atau `throw e;`) |
| `throws` | Di deklarasi/header method | **Memberi tahu** pemanggil bahwa method ini berpotensi melempar exception (`int faktorial(int n) throws Exception`) |

---

## 5. Studi Kasus Gabungan: Membaca Bilangan Positif (`ExceptionHandling7.java`)

Contoh terakhir di slide (Slide 26) menggabungkan semuanya — `while (true)`, `try`, multi-`catch`, `throw`, dan `throws` — untuk memastikan user hanya bisa memasukkan bilangan positif:

```java
import java.util.InputMismatchException;
import java.util.Scanner;

public class ExceptionHandling7 {
    public static void main(String[] args) {
        while (true) {
            try {
                int bilangan = bilpositif();
                System.out.println("Bilangan = " + bilangan);
                break;
            } catch (Exception e) {
                System.out.println(e);
            }
        }
    }

    public static int bilpositif() throws Exception {
        try {
            Scanner kbd = new Scanner(System.in);
            System.out.print("Masukkan bilangan positif : ");
            int bil = kbd.nextInt();

            if (bil < 0) {
                throw new Exception("Bilangan harus positif");
            }
            return bil;
        } catch (InputMismatchException e) {
            throw new Exception("Harus berupa bilangan");
        } catch (Exception e) {
            throw e;
        }
    }
}
```

Output:

```
Masukkan bilangan positif : -2
java.lang.Exception: Bilangan harus positif
Masukkan bilangan positif : dua
java.lang.Exception: Harus berupa bilangan
Masukkan bilangan positif : 2
Bilangan = 2
```

> **Catatan urutan `catch`:** Pada multi-catch, exception yang lebih **spesifik** (`InputMismatchException`) harus ditaruh **di atas** exception yang lebih umum (`Exception`). Kalau dibalik, Java akan error saat compile karena blok bawahnya tidak akan pernah tercapai.

---

## 6. Kesalahan umum saat praktikum

| Masalah | Penyebab | Solusi |
|---|---|---|
| Program *infinite loop* saat input huruf | Lupa membersihkan buffer `Scanner` setelah `InputMismatchException` | Tambahkan `kbd.nextLine();` di dalam blok `catch` |
| `exception ... has already been caught` | Menaruh `catch (Exception e)` di atas `catch` yang lebih spesifik | Pindahkan `catch (Exception e)` ke posisi paling bawah |
| `unreported exception Exception; must be caught or declared to be thrown` | Melempar `new Exception(...)` tanpa `catch` dan tanpa `throws` | Tambahkan `throws Exception` di header method atau tangkap dengan `try-catch` |
| Error sintaks pada `Throw` / `Finally` | Java peka huruf besar-kecil (*case-sensitive*) | Tulis semua kata kunci dengan huruf kecil: `try`, `catch`, `finally`, `throw`, `throws` |

---

## 7. Tugas / Demo Program (Slide 27)

Implementasikan **Exception Handling** ke dalam project Java yang sudah kamu buat masing-masing (di NetBeans).

Checklist minimal supaya implementasimu rapi:

- [ ] Bungkus bagian input user atau proses rawan error (array, pembagian, konversi angka, file) dengan `try ... catch`.
- [ ] Tangani minimal 1–2 kemungkinan kesalahan input (misalnya input bukan angka dengan `InputMismatchException`, atau nilai tidak valid dengan `throw new Exception(...)`).
- [ ] Pastikan program tidak langsung crash saat diberi input salah, dan berikan pesan error yang jelas (opsional: ulangi input dengan `while (true)` atau tampilkan blok `finally`).

---

## 8. Tes diri singkat

1. Apa bedanya `Error` dan `Exception` di Java? *(Error berasal dari masalah berat sistem/hardware dan tidak untuk ditangani program; Exception bisa ditangkap dan ditangani lewat `try-catch`.)*
2. Kalau kode di dalam `try` berjalan mulus tanpa error, apakah blok `finally` tetap jalan? *(Ya, `finally` selalu dieksekusi baik terjadi exception maupun tidak.)*
3. Kenapa di `catch (InputMismatchException e)` kita perlu memanggil `kbd.nextLine()`? *(Untuk membuang sisa teks input yang salah dari buffer `Scanner` supaya loop tidak berulang tanpa henti.)*
4. Apa perbedaan `throw` dan `throws`? *(`throw` dipakai di dalam method untuk melempar exception; `throws` dipakai di header method untuk mendeklarasikan bahwa method tersebut bisa melempar exception ke pemanggilnya.)*
5. Boleh tidak menaruh `catch (Exception e)` sebelum `catch (ArithmeticException e)`? *(Tidak boleh — akan compile error karena `Exception` sudah menangkap semuanya lebih dulu.)*
