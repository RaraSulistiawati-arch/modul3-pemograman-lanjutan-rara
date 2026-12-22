# Modul 3: Operasi File dengan Python

Project ini berisi contoh dan latihan sederhana untuk belajar membaca, menulis, menambahkan isi, mengganti nama, dan menghapus file menggunakan Python.

## Isi Project

| File | Kegunaan |
|---|---|
| `BacaFile.py`, `BacaFile2.py`, `BacaFile3.py` | Membaca isi `Latihan1.txt`, termasuk membaca baris demi baris. |
| `Latihan.py`, `LoopFile.py` | Membaca `data.txt` atau `Latihan1.txt` dengan beberapa cara. |
| `TulisFile.py`, `BacaTulisFile.py` | Menulis isi ke `data_baru.txt` atau `data.txt`. |
| `AppendFile.py` | Menambahkan teks ke bagian akhir `data_baru.txt` tanpa menghapus isi sebelumnya. |
| `RenameFile.py` | Mengganti nama `Latihan1.txt` menjadi `LatihanSaya.txt`. |
| `HapusFile.py` | Menghapus `data_baru.txt` jika file tersebut tersedia. |
| `Tugas.py` | Contoh menulis, membaca, mengganti nama, lalu menghapus file sementara. |
| `data.txt`, `data_baru.txt`, `Latihan1.txt`, `LatihanSaya.txt` | File teks untuk bahan latihan. |

## Persiapan

1. Pasang Python 3 dari [python.org](https://www.python.org/downloads/).
2. Buka Terminal atau PowerShell di folder project ini.
3. Pastikan Python sudah bisa digunakan:

   ```bash
   python --version
   ```

Project ini hanya menggunakan pustaka bawaan Python, jadi tidak perlu memasang paket tambahan.

## Menjalankan Program

Jalankan salah satu file Python dari folder project, misalnya:

```bash
python BacaFile.py
```

Ganti `BacaFile.py` dengan nama program yang ingin dicoba, seperti `AppendFile.py` atau `TulisFile.py`.

## Perhatian

Beberapa program mengubah file latihan. `TulisFile.py` dan `BacaTulisFile.py` menimpa isi file, `AppendFile.py` menambahkan teks, `RenameFile.py` mengganti nama file, sedangkan `HapusFile.py` menghapus `data_baru.txt`. `Tugas.py` membuat dan menghapus file sementara. Jalankan program-program tersebut hanya jika perubahan itu memang diinginkan. Buat salinan file terlebih dahulu jika ingin menjaga isi aslinya.
