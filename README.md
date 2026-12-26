# Modul 5 - Tipe Data dan Casting Python

Repository ini berisi contoh program Python untuk materi **Modul 5: Tipe Data dan Casting** pada mata kuliah Pemrograman Dasar Lanjutan.

Dokumentasi dan nama materi dibuat sesederhana mungkin agar mudah dipahami oleh pemula.

## Apa yang Dipelajari?

Pada modul ini, Anda akan mempelajari:

- tipe data dasar Python;
- perbedaan integer, float, string, dan boolean;
- casting eksplisit dan implisit;
- konversi input dari `input()` menjadi tipe data yang dapat dihitung;
- konversi antara list, tuple, set, dan dictionary;
- penanganan kesalahan konversi menggunakan `try` dan `except`.

## Struktur File

| File | Materi |
| --- | --- |
| `TipeData.py` | Contoh tipe data dasar |
| `CastingEksplisit.py` | Konversi tipe secara manual |
| `CastingImplisit.py` | Konversi tipe yang dilakukan Python otomatis |
| `CastingInput.py` | Mengonversi hasil `input()` |
| `CastingInt().py` | Mengubah nilai menjadi integer |
| `CastingPloat().py` | Mengubah nilai menjadi float |
| `CastingStr().py` | Mengubah nilai menjadi string |
| `CastingBool().py` | Mengubah nilai menjadi boolean |
| `KonversiList().py` | Mengubah nilai menjadi list |
| `KonversiTuple().py` | Mengubah list menjadi tuple |
| `KonversiSet().py` | Mengubah list menjadi set |
| `KonversiDict().py` | Mengubah list pasangan menjadi dictionary |
| `ErrorHandeling.py` | Contoh penanganan kesalahan konversi |
| `LatihanCasting.py` | Menghitung luas persegi panjang |
| `LatihanCasting2.py` | Mengolah dan menyimpan data pengguna |

## Persiapan

1. Instal Python 3.
2. Unduh atau clone repository ini.
3. Buka folder repository menggunakan terminal atau VS Code.

Untuk mengecek Python sudah terinstal:

```bash
python --version
```

## Cara Menjalankan

Contoh menjalankan file [TipeData.py](TipeData.py):

```bash
python TipeData.py
```

Jalankan file lain dengan mengganti nama filenya, misalnya:

```bash
python CastingEksplisit.py
```

Beberapa file meminta input dari pengguna. Ketik nilai yang diminta lalu tekan Enter.

## Pengenalan Tipe Data

### Integer

Integer adalah bilangan bulat.

```python
angka = 10
```

### Float

Float adalah bilangan dengan angka desimal.

```python
nilai = 3.14
```

### String

String adalah teks. String ditulis di dalam tanda kutip.

```python
teks = "Hai"
```

### Boolean

Boolean hanya memiliki dua nilai: `True` atau `False`.

```python
aktif = True
```

Untuk melihat tipe data suatu variabel:

```python
print(type(aktif))
```

## Casting atau Konversi Tipe

Casting berarti mengubah suatu nilai dari satu tipe data ke tipe data lain.

### Contoh eksplisit

```python
x = "123"
y = int(x)
print(y + 10)
```

`"123"` adalah string, sedangkan `int("123")` mengubahnya menjadi integer `123`.

### Contoh implisit

```python
x = 10
y = 3.5
hasil = x + y
print(hasil)
```

Python otomatis menyesuaikan tipe `x` sehingga operasi penjumlahan dapat dilakukan. Hasilnya bertipe float.

### Fungsi casting yang umum

- `int()` mengubah nilai menjadi integer.
- `float()` mengubah nilai menjadi float.
- `str()` mengubah nilai menjadi string.
- `bool()` mengubah nilai menjadi boolean.

Contoh:

```python
int("45")       # 45
float("3.14")   # 3.14
str(100)        # "100"
bool(0)         # False
```

## Input Pengguna

Fungsi `input()` selalu menghasilkan string. Jadi, jika pengguna memasukkan angka untuk dihitung, hasilnya perlu dikonversi.

```python
angka = int(input("Masukkan angka: "))
print(angka + 10)
```

Gunakan `float()` jika input dapat berupa angka desimal:

```python
panjang = float(input("Masukkan panjang: "))
```

## Konversi Struktur Data

### String ke list

```python
list("hello")
# ['h', 'e', 'l', 'l', 'o']
```

### List ke tuple

```python
tuple([1, 2, 3])
# (1, 2, 3)
```

### List ke set

```python
set([1, 2, 2, 3])
# {1, 2, 3}
```

`set` digunakan untuk menyimpan anggota unik. Urutan anggotanya tidak dijamin seperti pada list.

### List pasangan ke dictionary

```python
dict([("a", 1), ("b", 2)])
# {'a': 1, 'b': 2}
```

Pada dictionary, elemen pertama menjadi kunci dan elemen kedua menjadi nilai:

```python
data = {"nama": "Andi", "usia": 20}
print(data["nama"])
```

## Menangani Kesalahan Konversi

Konversi dapat gagal jika nilainya tidak sesuai. Contohnya `"abc"` tidak dapat diubah menjadi integer.

Gunakan `try` dan `except` agar program menampilkan pesan yang mudah dipahami:

```python
try:
    angka = int(input("Masukkan angka bulat: "))
    print("Angka:", angka)
except ValueError:
    print("Input harus berupa angka bulat.")
```

Alurnya:

1. Python mencoba menjalankan kode di dalam `try`.
2. Jika konversi gagal, Python menghasilkan `ValueError`.
3. Kode di dalam `except ValueError` dijalankan.
4. Program tidak berhenti dengan pesan traceback teknis.

## Catatan untuk Pemula

- Tanda kutip membuat sebuah nilai menjadi string.
- `input()` selalu menghasilkan string.
- Konversi ke integer tidak dapat dilakukan untuk teks selain angka bulat.
- `int(3.9)` menghasilkan `3`; bagian desimal dibuang, bukan dibulatkan.
- Gunakan `try`/`except` untuk mengantisipasi input pengguna yang salah.
- Beberapa nama file pada modul ini menggunakan ejaan yang berbeda dari nama modul fungsi, misalnya `CastingPloat().py` dan `ErrorHandeling.py`. Nama tersebut adalah nama file contoh dan bukan bagian dari sintaks Python.

## Lisensi

Repository ini digunakan untuk tujuan pembelajaran. Gunakan dan kembangkan kembali dengan tetap menyertakan sumber materi praktikum yang diberikan dosen.
