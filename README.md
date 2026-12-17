# Jam Kerja

![Jam Kerja: catat jam kerja Anda langsung dari menu bar macOS](gambar/social-preview.png)

Aplikasi menu bar macOS untuk mencatat berapa lama Anda memakai aplikasi dan website, lalu menjumlahkannya menjadi jam kerja harian. Semua catatan disimpan di laptop Anda sendiri. Aplikasi ini tidak memakai koneksi internet, kecuali untuk cek pembaruan kalau Anda menyalakannya.

Repo ini hanya berisi file rilis. Unduh versi terbaru di halaman [Releases](../../releases).

## Tampilan

![Laporan harian](gambar/1-hari.png)

## Fitur

- **Total jam kerja hari ini** langsung terlihat di menu bar, dengan ikon cincin yang terisi sesuai target harian.
- **Linimasa hari** dalam bentuk pita atau jam dinding, lengkap dengan waktu kerja, tidak aktif, dan tidak dicatat.
- **Laporan Hari, Minggu, Bulan** dengan grafik per hari dan garis target.
- **Daftar aplikasi dan website** beserta lama pemakaian masing-masing.
- **Pengecualian:** aplikasi atau website yang dikecualikan tidak dicatat sama sekali, termasuk namanya. Bisa memilih banyak sekaligus.
- **Panel menu bar** versi lengkap atau kompak.
- **Notifikasi** sekali sehari saat target jam kerja tercapai.
- **Ekspor CSV**.
- **Pembaruan dengan satu klik** (sejak 1.1.0, opsional): cek versi baru ke GitHub, lalu pasang lewat tombol **Perbarui**.
- Tampilan terang dan gelap, bisa dipakai penuh dengan keyboard, dan animasi mati otomatis kalau *Kurangi gerakan* dinyalakan.

| Panel menu bar | Panel kompak | Laporan minggu (gelap) |
|---|---|---|
| ![Panel](gambar/6-panel.png) | ![Panel kompak](gambar/6-panel-kompak.png) | ![Minggu](gambar/2-minggu.png) |

## Yang dihitung

- Waktu dihitung saat keyboard, mouse, atau trackpad dipakai. Kalau tidak disentuh lebih lama dari batas di Pengaturan (bawaan 5 menit), waktunya dihitung **tidak aktif**, dimulai dari sentuhan terakhir.
- Saat rapat (Zoom, Teams, FaceTime, Slack, atau Google Meet di browser yang sedang memakai mikrofon), waktu tetap dihitung walau laptop tidak disentuh.
- Layar terkunci dan sleep tidak dihitung.
- Jendela privat di Chrome, Brave, Safari, dan Search tidak dicatat.

## Kebutuhan

- macOS 26 atau lebih baru.
- Mac dengan chip Apple (M1 atau lebih baru). Mac Intel belum didukung.

## Cara memasang

1. Unduh `JamKerja-1.1.1.zip` dari [Releases](../../releases).
2. Buka zip-nya, lalu pindahkan **Jam Kerja.app** ke folder **Applications**.
3. Buka Jam Kerja. Ikon cincin akan muncul di menu bar.

### Kalau macOS menolak membuka aplikasi

Jam Kerja ditandatangani dengan sertifikat pribadi, bukan sertifikat Developer ID Apple, dan belum dinotarisasi. Karena itu, macOS akan memblokirnya saat pertama kali dibuka. Cara membukanya:

1. Buka Jam Kerja sekali sampai muncul peringatan, lalu klik **Selesai**.
2. Buka **System Settings → Privasi & Keamanan**, gulir ke bawah, lalu klik **Buka Saja** di samping pesan tentang Jam Kerja.
3. Buka Jam Kerja lagi, lalu pilih **Buka**.

Cara lain lewat Terminal:

```
xattr -dr com.apple.quarantine "/Applications/Jam Kerja.app"
```

Langkah ini hanya perlu dilakukan sekali.

### Periksa file unduhan (opsional)

Setiap rilis menyertakan file `.sha256`. Cocokkan dengan:

```
shasum -a 256 JamKerja-1.1.1.zip
```

## Izin yang diminta

| Izin | Untuk apa | Kalau tidak diberikan |
|---|---|---|
| **Automation**, per browser | Membaca alamat tab yang sedang dibuka, supaya website ikut tercatat | Browser tetap dicatat sebagai aplikasi, tanpa nama website |
| **Aksesibilitas** | Hanya untuk mengenali jendela privat Safari lewat judul jendela depan Safari | Safari tidak dicatat sama sekali, supaya jendela privat tidak ikut tercatat |
| **Notifikasi** | Memberi tahu saat target harian tercapai | Tidak ada notifikasi; pencatatan tetap jalan |

Izin browser bisa diatur di **Pengaturan → Izin membaca website** di dalam Jam Kerja.

## Pembaruan

- Buka **Pengaturan → Pembaruan**. Nyalakan **Periksa pembaruan otomatis** untuk cek sekali sehari, atau klik **Periksa sekarang**. Sakelar ini mati sampai Anda menyalakannya.
- Kalau ada versi baru, muncul notifikasi dan tombol **Perbarui** di panel menu bar. Tidak ada yang dipasang tanpa klik Anda.
- Sebelum memasang, Jam Kerja memeriksa checksum SHA-256 dan memastikan tanda tangan aplikasi baru sama dengan yang terpasang. Kalau tidak cocok, pembaruan dibatalkan.
- Pengguna versi 1.0.0 perlu mengunduh versi terbaru secara manual sekali. Pembaruan berikutnya bisa lewat tombol **Perbarui**.

## Privasi

- Catatan disimpan di `~/Library/Application Support/Jam Kerja/catatan.sqlite`, hanya di laptop Anda.
- Tidak ada akun atau pelacakan. Satu-satunya koneksi internet adalah cek pembaruan ke GitHub, dan hanya kalau Anda menyalakannya. Yang diambil hanya info rilis terbaru; catatan Anda tidak pernah dikirim.
- Ketikan tidak dicatat, dan layar tidak pernah difoto atau direkam.
- Aplikasi dan website yang Anda kecualikan tidak tertulis ke catatan, termasuk namanya.

## Pintasan keyboard

| Tombol | Aksi |
|---|---|
| ⌘1, ⌘2, ⌘3 | Hari, Minggu, Bulan |
| ⌘←, ⌘→ | Periode sebelumnya, berikutnya |
| ⌘T | Kembali ke hari ini |
| ⌘E | Ekspor CSV |
| ⌥⌘1, ⌥⌘2, ⌥⌘3 | Laporan, Pengecualian, Pengaturan |

## Menghapus aplikasi

1. Keluar dari Jam Kerja lewat panel menu bar → **…** → **Keluar dari Jam Kerja**.
2. Hapus **Jam Kerja.app** dari folder Applications.
3. Kalau catatannya juga mau dihapus, hapus folder `~/Library/Application Support/Jam Kerja`.

## Lisensi

Jam Kerja dirilis dengan [lisensi MIT](LICENSE): boleh dipakai, disalin, dan disebarkan ulang, termasuk untuk keperluan komersial, asalkan pemberitahuan hak cipta dan lisensinya ikut disertakan. Aplikasi diberikan apa adanya, tanpa jaminan.
