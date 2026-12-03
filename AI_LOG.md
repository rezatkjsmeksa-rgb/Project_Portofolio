# AI_LOG: Subnet Calculator

Catatan penggunaan AI pada projek akhir Python.
Pembuat: Reza Putra Pratama, kelas XI TKJ 1.
Isi sesuai juknis: tool, tujuan, contoh prompt, dan apa yang saya ubah atau putuskan sendiri.

## 1. Tool AI yang dipakai

- **Claude** (buatan Anthropic), lewat chat di claude.ai.
- Dipakai dari awal pengerjaan (sekitar 22 Oktober 2026) sampai awal Desember 2026.
- Tidak ada AI lain yang saya pakai.
- Guru sudah mengetahui bahwa kode projek ini dibuat dengan bantuan AI, dan saya sudah menjawab dengan jujur.

## 2. Tujuan penggunaan

1. Mencari ide projek yang berbeda dari teman dan cocok untuk portofolio jurusan TKJ.
2. Menulis kode secara bertahap (sedikit demi sedikit, sesuai arahan guru).
3. Menjelaskan konsep yang belum saya pahami (`ipaddress`, `try/except`, SQLite, Tkinter).
4. Membantu memperbaiki error Python dan masalah Git.
5. Membuat draf dokumentasi: README, catatan logbook, draf flowchart, dan poin untuk video.

Aturan yang saya patuhi: bagian Challenge di video dikerjakan langsung tanpa bertanya ke AI.

## 3. Kronologi penggunaan

| Tahap (sekitar) | Kebutuhan | Contoh prompt saya | Bantuan AI | Verifikasi atau keputusan saya |
|---|---|---|---|---|
| 22 Okt | Memilih ide projek | "kira' saya mau bikin project apa ya selain sertifikat Python? dan kalo bisa itu bikin project yang berbeda dengan semua teman saya dan bisa saya masukkan ke Portofolio saya untuk melamar kerja" | Memberi daftar ide bertema jaringan. Setelah saya minta lebih simpel ("jangan terlalu profesional untuk anak SMK"), AI menyarankan tiga ide. | Saya yang memilih **Subnet Calculator**, lalu menulis judul dan deskripsi di Google Sheet guru. Projek di-ACC guru. |
| 26-28 Okt | Kode dasar, modul, menu, bagi subnet | "guru saya menyuruh untuk mengerjakannya bertahap ... code yang anda berikan jangan langsung banyak, tapi sedikit-sedikit" | Kode per hari: hitung subnet, validasi input, `kalkulator.py`, menu, dan Bagi Subnet. | Saya menjalankan tiap tahap dan mengetes dengan `192.168.1.0/24` (host 254), lalu commit ke GitHub tiap tahap. |
| 26-28 Okt | Masalah Git | "cara menghapus proyek py yang memiliki garis horizontal", "kok loadingnya lama banget ya?" | Menjelaskan arti file bergaris coret, pesan commit, dan tab `COMMIT_EDITMSG`. | Saya mengikuti langkahnya (stage, commit, sync) sampai berhasil. |
| Akhir Okt | Database SQLite dan GUI | "ada masalah dengan git local" (disertai log) | `database.py` untuk riwayat dan `gui.py` Tkinter. AI membaca log dan menemukan pengaturan signing key yang kosong. | Saya mengatur ulang `user.signingkey`, lalu memeriksa dengan `git config --show-origin`. |
| Akhir Okt | Tampilan GUI | "tampilannya cuma warna putih, beda dengan demo yang anda berikan" | Memberi tema warna dan tab. | Saya yang menilai tampilan awal terlalu polos dan meminta perbaikan. |
| Akhir Okt | Membuat aplikasi `.exe` | (menempelkan hasil terminal PyInstaller) | Menjelaskan penyebab instalasi terputus dan cara membangun `.exe`. | Saya mengulang instalasi dan berhasil membangun `SubnetCalculator.exe`. |
| Okt-Nov | Fitur tambahan | "saya ingin tambah fitur lagi, untuk riwayat itu bisa di hapus dan yang login cuma bisa saya (pakai username dan password sendiri)" | Kode hapus riwayat, login, ekspor CSV, Cek IP, salin hasil, tombol Enter, hapus satu riwayat, tampilan biner, konversi prefix-mask, dan VLSM. | **Ide fitur login dan hapus riwayat berasal dari saya.** Saya mengirim kode lama saya supaya fitur baru ditambahkan ke situ, lalu menyelesaikan konflik Git yang muncul. Fitur login kemudian dihapus sebelum pengumpulan (lihat bagian 9). |
| Nov | Mutu kode dan tes | "cara ngetes di cli atau cmd win gimana?" | Memperbaiki perhitungan host untuk prefix /31 dan /32, membuat fungsi `hitung_host()`, dan `test_kalkulator.py`. | Saya menjalankan tes dari CMD. Hasilnya: **"Semua tes lulus"**. |
| Akhir Nov | Perbaikan tampilan | "saya ingin melihat semua hasil namun gak bisa geser ke atas maupun bawah" | Mengganti kotak hasil dengan `Text` berscrollbar. | **Saya yang menemukan masalahnya** saat membagi 100 subnet, lalu mengetes ulang. |
| Nov-Des | Dokumentasi dan video | "tolong baca juknis diatas, tolong buatkan flowchart" | Draf README, logbook, flowchart (Mermaid), dan poin untuk video. | Saya memeriksa ulang flowchart dan menyesuaikannya dengan kode, lalu memindahkannya ke folder `docs/`. |
| Des | Kepatuhan juknis | "tidak ada kata sandi di repository" | Menghapus fitur login admin dan memperbarui README serta alur program agar sesuai kode. | Saya menghapus login dari `gui.py`, menjalankan ulang aplikasi, dan memastikan semua tab tetap berfungsi. |
| Nov | Latihan memahami | (menjawab pertanyaan latihan) | AI berperan sebagai penguji dan menilai jawaban saya. | Beberapa jawaban awal saya keliru (misalnya perbedaan `Main.py` dan `gui.py`), dan saya mempelajarinya ulang. |

## 4. Pembagian peran pada kode

| File | Peran AI | Peran saya |
|---|---|---|
| `kalkulator.py` | Menulis fungsi `hitung_subnet`, `bagi_subnet`, `cek_ip`, `konversi_mask`, `vlsm` | Menentukan fitur yang dibutuhkan, menjalankan dan mengetes dengan input sendiri |
| `database.py` | Menulis fungsi simpan, ambil, dan hapus riwayat | Memeriksa data tersimpan setelah aplikasi ditutup |
| `gui.py` | Menulis tampilan Tkinter dan tab fitur | Meminta perbaikan tampilan dan scrollbar, mengetes semua tab |
| `Main.py` | Menulis versi terminal | Menjalankan semua menu |
| `test_kalkulator.py` | Menulis tes otomatis | Menjalankan tes |

Sebagian besar kode ditulis dengan bantuan AI. Saya tidak mengaku menulis semuanya sendiri. Bagian saya adalah menentukan kebutuhan, menjalankan, menguji, memperbaiki masalah, melakukan commit, dan mempelajari cara kerjanya.

## 5. Cara saya memverifikasi hasil AI

- [x] Menjalankan `Main.py` di terminal VS Code dan memeriksa menu.
- [x] Menjalankan `gui.py` dan memeriksa tampilan tiap tab.
- [x] Membangun dan menjalankan `SubnetCalculator.exe`.
- [x] Mengetes Bagi Subnet dengan 100 subnet dan menemukan hasil terpotong.
- [x] Menyelesaikan merge conflict di file kode.
- [x] Menjalankan `python test_kalkulator.py` sampai muncul "Semua tes lulus".
- [x] Mengetes prefix `/31` dan `/32` setelah perbaikan.
- [x] Memeriksa isi file CSV hasil ekspor (header dan jumlah baris sesuai riwayat).

## 6. Yang saya putuskan atau ubah sendiri

- Memilih Subnet Calculator dari beberapa pilihan, karena sesuai jurusan TKJ dan berbeda dari projek teman.
- Menentukan fitur login dan hapus riwayat, dan meminta tampilan yang lebih baik. Fitur login dihapus lagi sebelum pengumpulan agar tidak ada kata sandi di repository.
- Memilih Tkinter dan `.exe` sebagai bentuk aplikasi.
- Meminta kode diberikan sedikit demi sedikit agar ada perubahan tiap hari, sesuai arahan guru.
- Menggabungkan kode baru ke file lama saya dan menyelesaikan konflik Git.
- Menghapus fitur login, memperbarui README, dan menyesuaikan alur program di `docs/` dengan kode terbaru.

## 7. Kasus debugging (dibantu AI, saya yang menjalankan perbaikan)

1. **`SyntaxError: String literal is unterminated`** di `gui.py`: kode tertempel terpotong. Saya menghapus isi file, menempel ulang seluruh kode, dan menyimpan.
2. **Merge conflict** di `kalkulator.py`: file ada di dua versi karena saya mengunggah manual lewat GitHub. Saya memilih Accept Incoming Change, lalu stage, commit, dan sync.
3. **`fatal: either user.signingkey ... needs to be configured`**: pengaturan signing key kosong. Saya mengaturnya ulang dengan `git config --global`.
4. **`pyinstaller is not recognized`**: instalasi PyInstaller terputus. Saya mengulang instalasi sampai selesai.
5. **Hasil Bagi Subnet terpotong**: `Label` tidak bisa digulung. Diganti `Text` dengan `Scrollbar`.

## 8. Hal yang AI keliru atau saya koreksi

- AI sempat memberi kode hari ke-2 dan ke-3 padahal saya baru di hari ke-1, dan saya meminta agar mengikuti ritme saya.
- AI sempat menyebut batas pengumpulan 16 November, lalu saya koreksi menjadi 30 November. Setelah membaca juknis, batas akhir pengumpulan video adalah 6 Desember 2026.
- AI sempat menebak pembagian sesi logbook per tanggal, lalu saya jelaskan bahwa "tahap" berarti pertemuan.

## 9. Catatan

- Fitur login admin sudah dihapus dari aplikasi sebelum pengumpulan, sehingga tidak ada kata sandi yang tersimpan di repository.
- Bagian Challenge di video dikerjakan langsung dan tidak memakai AI.
