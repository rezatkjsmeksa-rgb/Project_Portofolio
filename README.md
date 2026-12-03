# Subnet Calculator

Subnet Calculator adalah aplikasi Python untuk menghitung dan membagi subnet jaringan IPv4. Aplikasi ini dibuat sebagai tugas akhir Python kelas XI TKJ untuk mempermudah perencanaan alamat IP, sekaligus melatih pemrograman terstruktur, pengelolaan database, dan pembuatan antarmuka aplikasi.

## Fitur

- **Hitung Subnet**: menampilkan network address, broadcast address, subnet mask, range host, dan jumlah host. Prefix /31 dan /32 ditangani secara khusus.
- **Konversi**: mengubah prefix (misalnya 24) menjadi subnet mask atau sebaliknya, lengkap dengan bentuk biner dan jumlah host.
- **Bagi Subnet**: membagi satu jaringan menjadi beberapa subnet dengan ukuran yang sama.
- **VLSM (Variable Length Subnet Mask)**: membagi jaringan menjadi beberapa subnet dengan kebutuhan jumlah host yang berbeda-beda agar penggunaan alamat IP lebih efisien.
- **Tampilan Biner**: menampilkan network address dan subnet mask dalam bentuk bilangan biner untuk membantu memahami pembagian jaringan.
- **Cek IP**: memeriksa apakah sebuah IP termasuk dalam jaringan tertentu, beserta jenisnya (Private atau Public).
- **Riwayat**: setiap perhitungan tersimpan otomatis di database SQLite. Riwayat bisa dihapus satu per satu atau semuanya, serta diekspor ke file CSV.
- **Dua Versi Tampilan**: menyediakan antarmuka jendela (Tkinter) dan antarmuka terminal dengan menu teks.

## Teknologi

- Python 3
- `ipaddress` untuk perhitungan jaringan
- `tkinter` untuk tampilan jendela
- `sqlite3` untuk database riwayat
- `csv` untuk ekspor data

## Struktur Projek

| File | Fungsi |
|---|---|
| `kalkulator.py` | Logika perhitungan subnet |
| `database.py` | Menyimpan, membaca, dan menghapus riwayat (SQLite) |
| `gui.py` | Tampilan jendela (Tkinter) |
| `Main.py` | Versi terminal dengan menu teks |

Logika perhitungan dipisahkan dari tampilan, sehingga fungsi yang sama dapat digunakan oleh versi jendela maupun versi terminal.

## Dokumentasi

Alur program (diagram Mermaid, pseudocode, dan pembagian file) dijelaskan di [`docs/alur-program.md`](docs/alur-program.md).

## Screenshot

| Hitung Subnet | Bagi Subnet |
|---|---|
| ![Hitung Subnet](docs/screenshot/hitung-subnet.png) | ![Bagi Subnet](docs/screenshot/bagi-subnet.png) |

| Cek IP | Konversi |
|---|---|
| ![Cek IP](docs/screenshot/cek-ip.png) | ![Konversi](docs/screenshot/konversi.png) |

| VLSM | Riwayat |
|---|---|
| ![VLSM](docs/screenshot/vlsm.png) | ![Riwayat](docs/screenshot/riwayat.png) |

## Cara Menjalankan

Pastikan Python 3 sudah terinstal di komputer.

Jalankan perintah berikut melalui terminal pada folder projek:

**Versi GUI (Tampilan Jendela):**

```bash
python gui.py
```

**Versi Terminal:**

```bash
python Main.py
```

## Nama Pembuat

**Reza Putra Pratama**

## Catatan

Projek ini dibuat secara bertahap dengan bantuan AI (Claude) sebagai pendamping belajar. Seluruh kode telah dijalankan, diuji, dan dipelajari oleh pembuatnya.