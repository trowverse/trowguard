# Memasang ekstensi Chrome (opsional)

TROWGUARD tetap jalan penuh tanpa ekstensi ini. Gunanya melepas tab yang menganggur dari RAM. Tabnya tetap ada dan dimuat lagi waktu dibuka.

Ekstensi ini belum ada di Chrome Web Store (toko ekstensi Chrome), jadi tidak ada tombol pasang biasa. Kamu menunjukkan sendiri foldernya ke Chrome, cukup sekali. Folder itu disiapkan TROWGUARD di laptopmu. Butuh Chrome versi 121 ke atas.

> **Baca dulu.** Ekstensi yang dimuat lewat Developer mode tidak diperiksa oleh Chrome Web Store. Muat hanya folder yang lokasinya disalin dari TROWGUARD, dan jangan ikuti cara ini untuk ekstensi dari orang yang tidak kamu kenal. Kalau tidak nyaman, lewati saja dan tutup tab yang tidak dipakai sendiri.

1. Di TROWGUARD, buka **Pengaturan**. Di bagian **Lepas tab Chrome**, klik **Sambungkan**.
2. Klik **Salin alamat**, tempel di kolom alamat Chrome, lalu tekan Enter.
3. Nyalakan **Developer mode** (Mode developer) di kanan atas.
4. Di TROWGUARD, klik **Salin lokasi folder**. Di Chrome, klik **Load unpacked**. Di Chrome berbahasa Indonesia tulisannya bisa **Muat yang belum dibuka**. Artinya: pasang ekstensi dari folder di laptop. Tempel lokasinya di kolom Folder, lalu klik **Select Folder** (Pilih Folder).
5. Kembali ke TROWGUARD. Statusnya biasanya menjadi tersambung dalam semenit. Kalau belum, pastikan TROWGUARD dan Chrome sama-sama jalan, lalu muat ulang ekstensinya di halaman ekstensi Chrome.

## Kenapa izinnya "membaca semua situs"?

Izin itu luas, jadi ini yang dilakukan dengannya:

| | |
|---|---|
| **Diperiksa di dalam Chrome** | Apakah ada kolom yang terisi, pesan WhatsApp yang belum terkirim, atau kiriman data yang belum selesai, dan seberapa berat tabnya |
| **Dikirim ke TROWGUARD di laptopmu** | Jumlah tab, serta nama situs dan ukuran tab yang berat |
| **Tidak disimpan dan tidak dikirim** | Isi ketikan, isi dan judul halaman, isi upload, dan alamat lengkap halaman |
| **Dikirim ke internet** | Tidak ada |

Nama situs yang pernah diingatkan disimpan di laptopmu supaya pengingatnya tidak berulang. Yang sudah lewat 24 jam dihapus waktu pengingat berikutnya muncul atau TROWGUARD dibuka lagi. Situs yang kamu pilih sendiri mau diapakan disimpan sampai data TROWGUARD dihapus.

TROWGUARD sendiri menghubungi internet untuk dua hal lain, yaitu ping ke `1.1.1.1` dan cek versi baru. Penjelasannya di [halaman utama](../README.md#keamanan-dan-privasi).

Tab yang bersuara, disematkan, atau berisi ketikan tidak dilepas. Tab yang terdeteksi sedang upload, atau selesai upload kurang dari 2 menit, juga tidak dilepas. Kalau kamu klik **Matiin dulu**, tab yang disematkan ikut dilepas karena kamu sendiri yang memilihnya. Pilihan itu diingat untuk GASPOL berikutnya, dan bisa diganti di Pengaturan. Kalau tabnya masih dipakai atau sedang upload, TROWGUARD menunggu dan mencobanya sampai 10 menit.

Tidak semua upload terdeteksi. Sebagian situs memakai cara lain (WebSocket atau WebRTC) yang bisa terlewat, terutama kalau pelan atau baru mulai. Biarkan tab upload terbuka di depan sampai selesai.

Selama tab dilepas, notifikasi dari tab itu berhenti.

## Melepas ekstensinya

Klik **Putuskan** di Pengaturan TROWGUARD, lalu hapus "TROWGUARD untuk Chrome" di halaman ekstensi Chrome.
