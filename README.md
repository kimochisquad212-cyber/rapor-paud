# Input Rapor PAUD

Aplikasi web satu halaman untuk guru PAUD: input nilai indikator (Sudah / Mulai / Belum), narasi rapor otomatis, dan cetak rapor A4 ke PDF (7 lembar per anak, sampul berwarna).

## Cara pakai singkat
1. Menu **Atur**: isi identitas lembaga, guru, kepala sekolah, semester, tahun ajaran, tema projek. Unggah logo sekolah dan logo Tut Wuri Handayani. Pilih **Model bingkai** (Klasik, Ornamen, Ceria, atau tanpa bingkai).
2. Menu **Atur > Impor dari Excel** (opsional), atau tambah anak satu per satu di menu **Anak**.
3. Menu **Nilai**: pilih anak, nilai indikator tiap aspek.
4. Menu **Rapor**: periksa pratinjau A4, edit narasi bila perlu, lalu **Cetak / Simpan PDF**. Di dialog cetak pilih ukuran **A4**, margin **Tidak ada**, dan nyalakan **Grafik latar belakang**.

## Data bisa dibuka di perangkat mana saja (sinkronisasi Google Drive)
Data disimpan di file JSON pada Google Drive Anda lewat Google Apps Script. Semua perangkat yang tersambung membaca dan menulis file yang sama.

1. Buka https://script.google.com > **Proyek baru**.
2. Hapus isi bawaan, tempel seluruh isi file `Code.gs`. Ganti `KODE_AKSES` dengan kode rahasia buatan Anda.
3. **Deploy > New deployment > Web app**. Execute as: **Me**. Who has access: **Anyone**. Setujui izin Drive saat diminta.
4. Salin URL Web App (berakhiran `/exec`).
5. Di aplikasi: **Atur > Sinkronisasi server**, tempel URL dan kode akses, tekan **Simpan dan sinkronkan**.
6. Untuk perangkat lain: tekan **Salin tautan untuk perangkat lain**, lalu buka tautan itu di perangkat tersebut. Sambungan terisi otomatis. Atau isi URL dan kode secara manual.

Sinkronisasi berjalan otomatis beberapa detik setelah ada perubahan, saat aplikasi dibuka kembali, dan tiap 1 menit. Bila dua perangkat mengubah data anak yang sama, perubahan terbaru yang dipakai. Tanpa internet, data tetap tersimpan di perangkat dan dikirim saat tersambung lagi.

Jaga kerahasiaan kode akses dan tautan sambung, karena siapa pun yang memilikinya bisa membaca data anak. Jika kode perlu diganti, ubah `KODE_AKSES`, lalu **Deploy > Manage deployments > Edit > New version**.

## Publish di GitHub Pages
1. Buat repository baru, unggah semua file di folder ini (index.html, manifest.webmanifest, sw.js, icon-192.png, icon-512.png). `Code.gs` tidak perlu diunggah.
2. Settings > Pages > Source: Deploy from a branch > branch main, folder / (root) > Save.
3. Alamat: https://NAMAAKUN.github.io/NAMAREPO/

## Penting
- Jangan mengunggah file Excel data anak ke repository publik.
- Pakai **Atur > Salin semua data (cadangan)** sesekali sebagai cadangan tambahan.
- Impor Excel memuat pustaka pembaca Excel dari cdnjs, jadi perlu internet pada saat impor saja.
