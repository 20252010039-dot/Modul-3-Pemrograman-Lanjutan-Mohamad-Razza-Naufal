# Modul 3 - Pengelolaan File dengan Python

Project ini berisi contoh dan latihan dasar untuk belajar mengelola file teks menggunakan Python. Materinya meliputi membaca file, menulis isi file, menambahkan teks, membaca baris satu per satu, mengganti nama file, dan menghapus file.

Penjelasan dibuat untuk membantu pemula memahami apa yang dilakukan setiap contoh. Jalankan program secara bertahap dan perhatikan file teks yang dibaca atau diubah.

## Materi yang dipelajari

### 1. Menentukan lokasi file

Contoh menggunakan `pathlib` untuk mencari file di folder yang sama dengan program Python:

```python
from pathlib import Path

file_path = Path(__file__).parent / "Latihan1.txt"
```

`Path(__file__).parent` berarti folder tempat program Python berada. Cara ini membuat program lebih mudah menemukan file pendampingnya.

### 2. Membaca file

Mode `"r"` berarti *read* (membaca). Contoh berikut membaca semua isi file:

```python
with open(file_path, "r", encoding="utf-8") as file:
    isi = file.read()
    print(isi)
```

Blok `with` akan menutup file secara otomatis setelah selesai digunakan. `encoding="utf-8"` membantu membaca teks dengan berbagai karakter.

Untuk membaca per baris, file bisa digunakan dalam perulangan:

```python
with open(file_path, "r", encoding="utf-8") as file:
    for baris in file:
        print(baris.strip())
```

`strip()` menghapus karakter kosong, termasuk penanda pindah baris, dari awal dan akhir teks.

### 3. Menulis dan menambahkan teks

Mode `"w"` berarti *write* (menulis). Jika file sudah ada, isi lamanya akan diganti. Jika belum ada, Python akan membuat file baru.

```python
with open("catatan.txt", "w", encoding="utf-8") as file:
    file.write("Baris pertama\n")
```

Mode `"a"` berarti *append* (menambahkan). Isi sebelumnya tetap ada dan teks baru ditulis di bagian akhir:

```python
with open("catatan.txt", "a", encoding="utf-8") as file:
    file.write("Baris tambahan\n")
```

Karakter `\n` membuat teks berikutnya dimulai pada baris baru.

### 4. Mengganti nama dan menghapus file

Project ini juga memperlihatkan fungsi `os.rename()` untuk mengganti nama file dan `os.remove()` untuk menghapus file. Contoh di `RenameFile.py` memeriksa kondisi file sebelum mengganti nama. Contoh di `HapusFile.py` memeriksa apakah file tersedia sebelum menghapusnya.

**Perhatian:** operasi ganti nama dan hapus mengubah file sungguhan di folder project. Pastikan memahami nama file yang digunakan sebelum menjalankan contoh tersebut.

## Daftar file

| File | Isi singkat |
|---|---|
| `BacaFile.py`, `BacaFile2.py`, `BacaFile3.py` | Membaca dan menampilkan seluruh isi `Latihan1.txt`. |
| `LoopFile.py` | Membaca `Latihan1.txt` baris demi baris. |
| `BacaTulisFile.py` | Menulis isi ke `data.txt`, lalu membaca dan menampilkan barisnya. |
| `Latihan.py` | Membaca `data.txt` menggunakan `.read()` dan perulangan. |
| `TulisFile.py` | Menulis isi baru ke `data_baru.txt` (mode `"w"`). |
| `AppendFile.py` | Menambahkan teks ke `data_baru.txt` (mode `"a"`). |
| `RenameFile.py` | Mengganti nama `Latihan1.txt` menjadi `LatihanSaya.txt` jika kondisi memungkinkan. |
| `HapusFile.py` | Menghapus `data_baru.txt` jika file tersebut tersedia. |
| `Tugas.py` | Contoh gabungan: menulis, membaca, mengganti nama, lalu menghapus file. |
| `Latihan1.txt`, `LatihanSaya.txt` | File teks contoh berisi data nama dan keterangan. |
| `data.txt`, `data_baru.txt` | File teks untuk contoh membaca dan menulis. |

## Cara menjalankan

1. Pastikan Python sudah terpasang.
2. Buka terminal pada folder project ini.
3. Jalankan salah satu contoh, misalnya:

   ```bash
   python BacaFile.py
   ```

4. Coba contoh lainnya dengan mengganti nama file Python pada perintah.

Di Windows, perintah `py BacaFile.py` juga dapat digunakan jika Python Launcher tersedia.

## Hal yang perlu diperhatikan saat mencoba

- Jalankan contoh baca seperti `BacaFile.py` terlebih dahulu.
- Menjalankan `TulisFile.py` akan mengganti isi `data_baru.txt`.
- Menjalankan `AppendFile.py` akan menambahkan baris ke `data_baru.txt`. Jika dijalankan berkali-kali, teks tambahan juga akan berulang.
- `RenameFile.py` dapat mengganti nama `Latihan1.txt`, sehingga contoh baca yang memerlukan file itu mungkin tidak bisa dijalankan setelahnya.
- `HapusFile.py` menghapus `data_baru.txt`, sedangkan `Tugas.py` membuat lalu menghapus `output.txt` dan `new_output.txt`.

Untuk mencoba dengan aman, simpan salinan file yang penting atau siapkan ulang file contoh setelah operasi yang mengubahnya.
