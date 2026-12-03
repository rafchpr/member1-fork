# Portofolio Individu Proyek Akhir Sistem Operasi

## 1. Identitas Mahasiswa
* **Nama:** Rafael Christian Pramuditya
* **NIM:** 2510512056
* **Kelas / Kelompok:** Kelas PBI, Kelompok 1
* **Judul Proyek:** Pilihan 5A, Sistem Otomasi Backup dan Pemulihan Data Linux
* **Peran:** Anggota 1 (Validasi Sumber dan Parameter, serta Konfigurasi Bersama)

## 2. Asal Proyek dan Daftar Anggota Kelompok
Proyek ini dikerjakan secara berkelompok oleh 5 mahasiswa pada mata kuliah Sistem Operasi dan Praktikum Sistem Operasi (Semester Ganjil 2026/2027, S1 Sistem Informasi, FIK UPN Veteran Jakarta). Repository pribadi ini merupakan hasil fork dari repository utama kelompok, sehingga seluruh kode di dalamnya bukan merupakan karya tunggal saya, melainkan hasil kerja sama seluruh anggota berikut:

* **Repository Utama Kelompok:** https://github.com/DaTRP-06/os-5a-automated-backup
* **Repository Pribadi (Fork):** https://github.com/rafchpr/member1-fork
* **Daftar Anggota Kelompok 1:**
  1. Rafael Christian Pramuditya (2510512056), Anggota 1: Validasi sumber, parameter CLI, dan konfigurasi bersama
  2. Naila Izzatul Kamilah (2510512101), Anggota 2: Pembuatan arsip `.tar.gz` bertimestamp dan hak akses tujuan
  3. Yohanes Steven Hasiolan (2510512087), Anggota 3: Pembuatan dan verifikasi checksum `sha256sum`
  4. Tiffana Ryadinka Zylastia (2510512107), Anggota 4: Pemulihan data (restore) ke direktori uji
  5. Ardaffa Ihsan Sulus (2510512005), Anggota 5: Concurrency lock (`flock`), log, laporan `output/laporan.txt`, benchmark CPU/memori, dan aktivitas Docker read-only

## 3. Kontribusi Pribadi
Bagian yang saya kerjakan dalam proyek kelompok ini meliputi:

1. **Penyusunan Konfigurasi Bersama (`config/backup.conf`):**
   Membuat berkas konfigurasi terpusat tanpa data rahasia yang dipakai bersama oleh seluruh anggota. Di dalamnya diatur path direktori kerja (`SOURCE_DIR`, `BACKUP_DIR`, `RESTORE_DIR`, `LOG_DIR`, `OUTPUT_DIR`, `LOCK_DIR`), nama file runtime (`LOCK_FILE`, `LOG_FILE`, `REPORT_FILE`), format penamaan arsip (`backup_YYYYMMDD_HHMMSS.tar.gz`), kebijakan izin akses non-root (`DIR_MODE=750`, `OUTPUT_DIR_MODE=755`, `ARCHIVE_MODE=640`), serta standar exit code `0` sampai `6`. Setiap variabel menggunakan pola `${VAR:-default}` agar mudah diuji dengan path sementara tanpa mengubah isi konfigurasi utama.
2. **Pembuatan Script Validasi Awal (`scripts/validate.sh`):**
   Membangun modul validasi berbasis Bash (`set -uo pipefail`) yang bertindak sebagai gerbang awal sebelum tahap pengarsipan berjalan. Script ini menangani pembacaan argumen CLI (`-s/--source`, `-d/--dest`, `-c/--config`, `-h/--help`), memuat `config/backup.conf`, melakukan pencatatan log terstruktur (waktu ISO-8601, level `INFO`/`WARN`/`ERROR`, PID `$$`, user `whoami`, dan nama script), serta memeriksa keberadaan, tipe direktori, izin baca dan eksekusi (`-r` dan `-x`), normalisasi path (`realpath`) agar sumber dan tujuan tidak identik, serta pengecekan isi direktori memakai perulangan (`shopt -s nullglob dotglob`) untuk memastikan direktori sumber tidak kosong dan isinya dapat dibaca.
3. **Penyusunan Dokumentasi Awal dan Skenario Uji Anggota 1:**
   Menyusun draf analisis konsep sistem operasi untuk bagian validasi sumber dan parameter, merancang skenario uji positif (`TC-01`) dan negatif (`TC-02`), serta ikut mengisi lembar checkpoint mandiri kelompok (CP-2 tahap H-14).

## 4. Bukti Kontribusi
Kontribusi saya tercatat langsung pada riwayat Git repository utama kelompok:

* **Commit Implementasi Utama:** `e0228c8` (`Member 1 (H-14)` pada branch `member1`)
  Tautan: https://github.com/DaTRP-06/os-5a-automated-backup/commit/e0228c8
* **Penggabungan ke Branch `main`:** `8ea73bc` (`Merge pull request #1 from DaTRP-06/member1`)
  Tautan: https://github.com/DaTRP-06/os-5a-automated-backup/commit/8ea73bc
* **Berkas Utama yang Dikerjakan:**
  * `config/backup.conf`
  * `scripts/validate.sh`
* **Bukti Integrasi dan Pengujian:**
  * `scripts/backup.sh` (commit integrasi `daa9cb8` yang memanggil `scripts/validate.sh` sebelum lock dan pengarsipan)
  * `evidence/scenario_tests.txt` (catatan eksekusi skenario `[1+]` dan `[1-]`)

## 5. Skenario Individu (Positif dan Negatif)
* **Tujuan:** Memastikan sistem hanya memproses direktori sumber yang valid, dapat dibaca, dan tidak kosong, serta menolak argumen yang keliru atau sumber yang kosong/tidak tersedia sebelum tahap pengarsipan berjalan.
* **Skenario Positif (+):**
  * **Langkah:** Menjalankan validasi dengan direktori sumber dummy yang ada, memiliki izin baca/eksekusi, dan berisi berkas, misalnya `bash scripts/validate.sh --source /tmp/os5a_test/src --dest /tmp/os5a_test/dest`, lalu memeriksa `echo $?`.
  * **Hasil dan Verifikasi:** Script menampilkan pesan `INFO` (`Validation passed: source='/tmp/os5a_test/src' (1 item(s)), dest='/tmp/os5a_test/dest'`) beserta PID dan nama user, lalu keluar dengan `exit 0`. Hasil nyata tercatat pada `evidence/scenario_tests.txt` bagian `[1+] VALIDATE PASS` (`PID:26272`, `EXIT: 0`).
* **Skenario Negatif (-):**
  * **Langkah:** Menjalankan `scripts/validate.sh` pada kondisi direktori sumber kosong, direktori tidak ditemukan, atau parameter CLI tidak valid, lalu segera mengecek `echo $?`.
  * **Hasil dan Verifikasi:** Script menolak masukan, mencetak pesan kesalahan `ERROR` ke `stderr`, dan keluar dengan `exit 2`. Hasil nyata tercatat pada `evidence/scenario_tests.txt` bagian `[1-] VALIDATE FAIL (EMPTY DIR)` dengan `EXIT: 2`. Ketika `validate.sh` dipanggil dari `scripts/backup.sh`, nilai `exit 2` ini langsung menghentikan proses sehingga arsip kosong tidak sempat dibuat.

## 6. Analisis Konsep Sistem Operasi
Pekerjaan pada modul validasi dan konfigurasi ini berkaitan langsung dengan beberapa konsep Sistem Operasi berikut:

* **Sistem Berkas dan I/O (File System & I/O):** Setiap file dan direktori di Linux memiliki metadata pada inode yang menyimpan tipe berkas dan izin akses. Pada `scripts/validate.sh`, operator `-e` dan `-d` memeriksa keberadaan dan tipe direktori melalui metadata tersebut. Operator `-r` dan `-x` memastikan user yang menjalankan proses punya izin baca untuk melihat daftar isi direktori dan izin eksekusi untuk menelusuri isi di dalamnya. Penggunaan `shopt -s nullglob dotglob` bersama perulangan `for` juga melibatkan operasi I/O pembacaan entri direktori (termasuk file tersembunyi) serta penulisan log ke berkas `LOG_FILE` jika tersedia, sedangkan fungsi `normalize_path` (`realpath`) mencegah kondisi backup rekursif ketika path sumber dan tujuan mengarah ke direktori yang sama.
* **Proses dan Exit Status:** Setiap kali `scripts/validate.sh` dipanggil, shell membuat proses anak (child process) dengan PID sendiri (`$$`) yang berjalan di bawah akun pengguna aktif (`whoami`). Script memisahkan pesan normal ke `stdout` dan pesan kesalahan ke `stderr`, lalu mengembalikan exit status terstandar ke parent process (`scripts/backup.sh`). Nilai `0` menandakan validasi lolos sehingga pipeline boleh lanjut ke tahap lock dan pengarsipan, sedangkan nilai `2` memberi sinyal gagal agar parent process langsung berhenti dengan aman.
* **Proteksi dan Pembagian Tanggung Jawab:** Melalui `config/backup.conf`, kelompok menetapkan aturan hak akses minimum (`750` untuk direktori kerja, `640` untuk arsip, dan `755` untuk direktori `output/`). Pada `scripts/validate.sh`, pengecekan izin tulis direktori tujuan (`-w`) sengaja tidak dijadikan kondisi gagal `exit 2` agar menjadi tanggung jawab modul pengarsipan Anggota 2 (`exit 3`). Hal ini juga terlihat pada `evidence/scenario_tests.txt` bagian `[2-] ARCHIVE FAIL (READ-ONLY DEST)`, di mana `validate.sh` lolos lalu tahap arsip menolak tujuan read-only dengan `EXIT: 3`.

## 7. Kendala dan Penyelesaian
Beberapa kendala nyata yang sempat saya alami saat pengerjaan antara lain:

1. **Batas Pengecekan yang Hampir Tumpang Tindih dengan Anggota 2:**
   Awalnya sempat muncul kebingungan apakah pengecekan izin tulis pada direktori tujuan (`-w`) sebaiknya ikut ditolak di `validate.sh`. Jika ditolak di sana, skenario negatif Anggota 2 (tujuan read-only, `exit 3`) tidak akan pernah tercapai karena sudah terhenti di `exit 2`. Penyelesaiannya, saya membatasi `validate.sh` pada pengecekan argumen, keberadaan/izin/isi direktori sumber, serta validasi bahwa path tujuan bukan file biasa dan tidak sama dengan sumber, sedangkan izin tulis tujuan sepenuhnya ditangani pada tahap pengarsipan (`exit 3`).
2. **Perbedaan Format Akhir Baris (Windows CRLF vs Linux LF):**
   Karena pengembangan awal saya lakukan di lingkungan Windows sebelum dijalankan di VM Linux, ada risiko script Bash gagal dieksekusi di Linux jika tersimpan dengan akhir baris CRLF. Untuk mengatasinya, saya memastikan `config/backup.conf` dan `scripts/validate.sh` tersimpan dalam format LF serta mengecek sintaksnya terlebih dahulu dengan `bash -n` sebelum digabungkan ke branch `main` lewat Pull Request #1.
3. **Kesesuaian Path Log saat Pengujian Mandiri:**
   Saat script diuji secara mandiri tanpa direktori `/var/lib/os5a-backup/logs`, penulisan log bisa gagal dan mengganggu kode keluar. Penyelesaiannya, fungsi `_write_log` di `validate.sh` mengecek dulu apakah direktori dan file log dapat ditulis sebelum melakukan append, sehingga pesan tetap tampil di terminal dan exit status tetap akurat.

## 8. Refleksi Pribadi
Dari pengerjaan proyek ini, saya jadi lebih paham bagaimana perintah dasar dan operator uji di Bash sebenarnya berhubungan langsung dengan sistem berkas Linux, hak akses direktori (`r` dan `x`), serta komunikasi antar proses melalui exit status (`$?`). Saya juga belajar alur kerja kolaborasi Git secara nyata, mulai dari membuat branch terpisah, menyepakati file konfigurasi bersama supaya modul tiap anggota tidak saling bentrok, sampai melakukan Pull Request dan sinkronisasi fork pribadi.

Ke depannya, hal yang masih perlu saya pelajari lebih dalam adalah pengujian keamanan dan izin akses pada skenario direktori bertingkat (subdirektori yang lebih dalam secara rekursif) serta pendalaman materi sinkronisasi proses dan pemantauan kinerja CPU/memori di Linux secara langsung.
