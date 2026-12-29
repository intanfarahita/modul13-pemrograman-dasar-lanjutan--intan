# Modul 13 - Variabel Statis dan Variabel Instance

Folder ini berisi contoh dan latihan Python tentang dua jenis variabel dalam pemrograman berorientasi objek (OOP): variabel instance dan variabel statis (variabel kelas).

Penjelasan di README ini dibuat sebagai panduan awal. Cobalah menjalankan file satu per satu, lalu ubah beberapa nilai untuk melihat perbedaannya.

## Tujuan belajar

Setelah mempelajari modul ini, kamu diharapkan dapat:

- membedakan data milik satu objek dan data yang dibagikan oleh satu kelas;
- membuat dan menggunakan variabel instance serta variabel statis;
- memahami perbedaan sederhana antara method biasa, `@classmethod`, dan `@staticmethod`;
- menerapkan konsep tersebut dalam contoh mahasiswa, pegawai, buku, dan karyawan.

## Konsep utama

Anggap sebuah **kelas** sebagai cetakan, sedangkan **objek** adalah benda yang dibuat dari cetakan itu. Contohnya, `Mobil` adalah kelas dan `mobil1` adalah salah satu objeknya.

### Variabel instance

Variabel instance adalah data yang bisa berbeda untuk setiap objek. Variabel ini biasanya dibuat dengan `self` di dalam `__init__`.

```python
class Mobil:
    def __init__(self, merek):
        self.merek = merek

mobil1 = Mobil("Toyota")
mobil2 = Mobil("Honda")
```

`mobil1.merek` berisi `"Toyota"`, sedangkan `mobil2.merek` berisi `"Honda"`. Setiap objek memiliki nilai `merek` sendiri.

### Variabel statis (variabel kelas)

Variabel statis ditulis langsung di dalam kelas, di luar method. Variabel ini dapat dipakai bersama oleh objek-objek dari kelas tersebut.

```python
class Mobil:
    jumlah_roda = 4
```

`jumlah_roda` adalah nilai milik kelas `Mobil`. Umumnya, akses atau perubahan data bersama dilakukan melalui nama kelas, misalnya `Mobil.jumlah_roda`.

> Catatan: jika menulis `mobil1.jumlah_roda = 6`, Python membuat atau mengubah atribut khusus untuk `mobil1`; nilai pada `Mobil.jumlah_roda` tidak ikut berubah.

### Method biasa, class method, dan static method

- **Method biasa** menerima `self` dan biasanya bekerja dengan data milik satu objek.
- **`@classmethod`** menerima `cls` dan biasanya bekerja dengan data milik kelas.
- **`@staticmethod`** tidak otomatis menerima `self` atau `cls`. Method ini berguna untuk fungsi yang berkaitan dengan kelas, tetapi tidak perlu membaca atau mengubah data objek maupun kelas.

## Urutan belajar yang disarankan

1. Buka `VariabelStatis.py` dan `VariabelInstance.py`. Perhatikan atribut mana yang ditulis pada kelas dan mana yang ditulis dengan `self`.
2. Buka `AksesStaticVariable_InstanceVariable.py`. Lihat bagaimana jumlah mahasiswa bertambah ketika objek `Mahasiswa` dibuat.
3. Buka `ImplementasiStaticVariabledanPenggunaannya.py`. Pelajari penggunaan `@staticmethod` untuk menghitung luas dan keliling lingkaran.
4. Lanjutkan ke `Latihan.py` dan `StudiKasus.py` untuk melihat contoh yang lebih lengkap.
5. Kerjakan atau baca `Tugas.py` sebagai contoh program manajemen karyawan yang menggabungkan beberapa konsep modul.

## Daftar file

| File | Isi |
|---|---|
| `VariabelStatis.py` | Contoh variabel kelas `jumlah_roda` dan variabel instance `merek`. |
| `VariabelInstance.py` | Contoh atribut instance, termasuk warna mobil yang berbeda untuk tiap objek. |
| `AksesStaticVariable_InstanceVariable.py` | Contoh data mahasiswa dan penghitung jumlah objek mahasiswa. |
| `ImplementasiStaticVariabledanPenggunaannya.py` | Contoh nilai `pi` dan static method untuk menghitung lingkaran. |
| `Latihan.py` | Contoh pegawai, jumlah pegawai, dan nama perusahaan. |
| `StudiKasus.py` | Program pencatatan buku dan statistik harga buku. |
| `Tugas.py` | Program manajemen karyawan, total gaji, dan kenaikan gaji. |

## Cara menjalankan

Pastikan Python 3 sudah terpasang. Buka terminal di folder ini, lalu jalankan salah satu file:

```text
python VariabelStatis.py
```

Jika perintah `python` tidak dikenali di Windows, coba:

```text
py VariabelStatis.py
```

Ganti nama file pada perintah tersebut untuk mencoba contoh lainnya. `StudiKasus.py` dan `Tugas.py` menampilkan menu dan meminta input dari pengguna, sedangkan file contoh lainnya langsung menampilkan hasil.

## Hal yang perlu diperhatikan

- Data pada program-program ini disimpan di memori. Data akan kembali dari awal ketika program dihentikan dan dijalankan lagi.
- Pada program buku dan karyawan, coba tambahkan beberapa data lalu pilih menu statistik atau informasi perusahaan.
- Saat mempelajari variabel kelas, amati perbedaan antara mengaksesnya menggunakan `NamaKelas.atribut` dan `objek.atribut`.

Selamat belajar dan bereksperimen!
