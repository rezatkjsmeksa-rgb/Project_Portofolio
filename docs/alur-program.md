# Alur Program

Dokumen ini menjelaskan alur program **Subnet Calculator**: dari mana program dimulai, percabangan, perulangan, dan bagaimana program berakhir. Diagram ditulis dengan Mermaid, sehingga tampil otomatis sebagai gambar di GitHub.

## 1. Alur utama aplikasi (`gui.py`)

```mermaid
flowchart TD
    A([Mulai]) --> B["Siapkan database<br/>buat_tabel()"]
    B --> C["Tampilkan jendela utama<br/>6 tab fitur"]
    C --> D["Pakai fitur<br/>Hitung, Bagi, Cek, Konversi, VLSM, Riwayat"]
    D --> E{Jendela ditutup?}
    E -- Tidak --> D
    E -- Ya --> F([Selesai])
```

## 2. Alur proses Hitung Subnet

```mermaid
flowchart TD
    A([Mulai: klik Hitung]) --> B["Ambil input<br/>entry_ip.get()"]
    B --> C{Input valid?}
    C -- Tidak --> D["Pesan error<br/>except ValueError"]
    D --> I([Selesai])
    C -- Ya --> E["Hitung subnet<br/>hitung_subnet()"]
    E --> F[Tampilkan hasil]
    F --> G["Simpan ke riwayat<br/>simpan() di database.py"]
    G --> H[Perbarui tab Riwayat]
    H --> I
```

## 3. Penjelasan alur

| Unsur | Penjelasan |
|---|---|
| **Awal program** | `gui.py` dijalankan, `buat_tabel()` menyiapkan database `riwayat.db`, lalu jendela utama muncul. |
| **Percabangan (if/else)** | Setiap fitur memakai `try` dan `except` untuk memeriksa apakah input valid atau menimbulkan `ValueError`. |
| **Perulangan** | Jendela utama terus menunggu aksi pengguna lewat `mainloop()` sampai ditutup. Pada versi terminal (`Main.py`), `while True` menampilkan menu berulang sampai memilih Keluar. |
| **Akhir program** | Program selesai saat jendela utama ditutup. |

## 4. Pseudocode

```text
MULAI
  siapkan database
  tampilkan jendela utama
  ULANGI sampai jendela ditutup
    tunggu pengguna memilih fitur
    COBA jalankan fitur
    JIKA input tidak valid
      tampilkan pesan error
    JIKA TIDAK
      tampilkan hasil dan simpan ke riwayat
SELESAI
```

## 5. Pembagian file

| File | Peran dalam alur |
|---|---|
| `gui.py` | Tampilan jendela dan penghubung ke fungsi lain |
| `Main.py` | Versi terminal dengan menu teks |
| `kalkulator.py` | Logika perhitungan (`hitung_subnet`, `bagi_subnet`, `cek_ip`, `konversi_mask`, `vlsm`) |
| `database.py` | Menyimpan, membaca, dan menghapus riwayat di SQLite |
