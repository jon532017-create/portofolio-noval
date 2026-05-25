# Kasir Kantin Sekolah 🏫

Program kasir sederhana untuk menghitung total belanja di kantin sekolah, dibuat menggunakan C++.

## Fitur
- Input jumlah jenis barang secara dinamis
- Menghitung subtotal per barang
- Menampilkan struk belanja yang rapi
- Menghitung kembalian otomatis
- Validasi uang bayar tidak cukup

## Cara Kompilasi & Menjalankan

### Linux / Mac
```bash
g++ kasir.cpp -o kasir
./kasir
```

### Windows (MinGW)
```bash
g++ kasir.cpp -o kasir.exe
kasir.exe
```

## Contoh Output

```
=== KASIR KANTIN SEKOLAH ===
Masukkan jumlah jenis barang: 2

Barang ke-1
  Nama barang  : Nasi Goreng
  Jumlah       : 2
  Harga satuan : Rp 8000

Barang ke-2
  Nama barang  : Es Teh
  Jumlah       : 3
  Harga satuan : Rp 3000

--- STRUK BELANJA ---
Barang            Qty  Harga       Subtotal
---------------------------------------------
Nasi Goreng       2    Rp 8000     Rp 16000
Es Teh            3    Rp 3000     Rp 9000
---------------------------------------------
TOTAL BELANJA    : Rp 25000
Masukkan uang bayar : Rp 30000
Kembalian           : Rp 5000
Terima kasih!
```

## Konsep yang Digunakan
- `struct` untuk menyimpan data barang
- `for loop` untuk iterasi input dan output
- `if / else` untuk validasi pembayaran
- `iomanip` (`setw`, `setprecision`) untuk format output rapi

## Dibuat untuk
Tugas mata pelajaran Informatika / Pemrograman Dasar C++
