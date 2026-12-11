# Latihan Pertemuan 11: Exception Handling

Kerjakan 5 soal berikut menggunakan bahasa **Java** (bisa di NetBeans maupun terminal dengan `javac` / `java`).

---

## Soal 1 — Tebak Output (`try`, `catch`, `finally`)

Perhatikan potongan kode berikut. Tuliskan **output lengkap** yang akan muncul di console saat program dijalankan, lalu jelaskan singkat apakah baris `"B"` ikut tercetak atau tidak beserta alasannya.

```java
public class Soal1 {
    public static void main(String[] args) {
        int[] angka = {10, 20, 30};
        try {
            System.out.println("A");
            System.out.println(angka[3]);
            System.out.println("B");
        } catch (ArrayIndexOutOfBoundsException e) {
            System.out.println("C");
        } finally {
            System.out.println("D");
        }
        System.out.println("E");
    }
}
```

---

## Soal 2 — Identifikasi Jenis Exception

Sebutkan **nama class Exception** di Java yang akan muncul pada masing-masing potongan kode berikut:

1. `int hasil = 15 / 0;`
2. `String nama = null; System.out.println(nama.length());`
3. `int nilai = Integer.parseInt("sepuluh");`
4. `int[] data = {1, 2}; System.out.println(data[5]);`

---

## Soal 3 — Cari dan Perbaiki Bug (*Debugging*)

Kode di bawah ini bermaksud meminta input umur berupa angka secara berulang sampai valid. Namun terdapat **2 kesalahan** pada kode tersebut. Temukan keduanya, jelaskan penyebabnya, lalu tulis versi perbaikannya.

```java
Scanner sc = new Scanner(System.in);
while (true) {
    try {
        System.out.print("Masukkan umur: ");
        int umur = sc.nextInt();
        System.out.println("Umur: " + umur);
        break;
    } catch (Exception e) {
        System.out.println("Terjadi error lain.");
    } catch (InputMismatchException e) {
        System.out.println("Harus berupa angka!");
    }
}
```

---

## Soal 4 — Penggunaan `throw` dan `throws`

Buatlah sebuah method `public static void tarikSaldo(int saldo, int jumlah) throws Exception` dengan ketentuan:

- Jika `jumlah <= 0`, lempar exception dengan pesan `"Jumlah penarikan harus lebih dari 0"`.
- Jika `jumlah > saldo`, lempar exception dengan pesan `"Saldo tidak mencukupi"`.
- Jika valid, tampilkan `"Penarikan berhasil. Sisa saldo: " + (saldo - jumlah)`.

Kemudian panggil method tersebut dari `main()` di dalam blok `try-catch` (uji dengan kasus gagal, misalnya `tarikSaldo(50000, 100000)`) dan tampilkan pesan error menggunakan `e.getMessage()`.

---

## Soal 5 — Praktik Ngoding (Multi-catch + Loop + `finally`)

Buat program Java sederhana yang meminta user memasukkan dua bilangan bulat `a` dan `b` melalui `Scanner`, lalu menampilkan hasil pembagian `a / b`. Ketentuan:

1. Tangani jika user memasukkan bukan angka (`InputMismatchException`).
2. Tangani jika `b` bernilai `0` (`ArithmeticException`).
3. Gunakan `while (true)` agar user diminta mengulang input sampai pembagian berhasil.
4. Gunakan blok `finally` untuk mencetak `"--- Proses pengecekan selesai ---"` pada setiap percobaan.
