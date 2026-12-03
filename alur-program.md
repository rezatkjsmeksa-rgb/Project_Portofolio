# Alur Program

Dokumen ini menjelaskan alur program **Subnet Calculator**: dari mana program dimulai, percabangan, perulangan, dan bagaimana program berakhir. Diagram ditulis dengan Mermaid, sehingga tampil otomatis sebagai gambar di GitHub.

## 1. Alur utama aplikasi (`gui.py`)

```mermaid
flowchart TD
    A([Mulai]) --> B["Siapkan database<br/>buat_tabel()"]
    B --> C[Tampilkan jendela login]
    C --> D{Login benar?}
    D -- Tidak --> E["Pesan gagal<br/>ulangi login"]
    E --> C
    D -- Ya --> F["Tampilkan jendela utama<br/>6 tab fitur"]
    F --> G["Pakai fitur<br/>Hitung, Bagi, Cek, VLSM, dll."]
    G --> H{Jendela ditutup?}
    H -- Tidak --> G
    H -- Ya --> I([Selesai])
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
| **Awal program** | `gui.py` dijalankan, `buat_tabel()` menyiapkan database `riwayat.db`, lalu jendela login muncul. |
| **Percabangan (if/else)** | Login memeriksa kecocokan username dan password. Setiap fitur memakai `try` dan `except` untuk memeriksa apakah input valid atau menimbulkan `ValueError`. |
| **Perulangan** | Login diulang selama salah. Jendela utama terus menunggu aksi pengguna lewat `mainloop()` sampai ditutup. Pada versi terminal (`Main.py`), `while True` menampilkan menu berulang sampai memilih Keluar. |
| **Akhir program** | Program selesai saat jendela utama ditutup, atau saat jendela login ditutup tanpa masuk (`SystemExit`). |

## 4. Pseudocode

```text
MULAI
  siapkan database
  ULANGI sampai login benar atau jendela login ditutup
    tampilkan jendela login
    JIKA username dan password cocok
      lanjut
    JIKA TIDAK
      tampilkan pesan gagal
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
| `gui.py` | Tampilan jendela, login, dan penghubung ke fungsi lain |
| `Main.py` | Versi terminal dengan menu teks |
| `kalkulator.py` | Logika perhitungan (`hitung_subnet`, `bagi_subnet`, `cek_ip`, `konversi_mask`, `vlsm`) |
| `database.py` | Menyimpan, membaca, dan menghapus riwayat di SQLite |
