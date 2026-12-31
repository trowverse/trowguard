<div align="center">

<img src="gambar/banner.png" alt="TROWGUARD, lihat siapa yang bikin laptopmu berat, lalu tutup atau tidurkan" width="100%">

# TROWGUARD

**Penjaga RAM dan CPU untuk laptop Windows. Gratis, semua fiturnya terbuka.**

[![Rilis terbaru](https://img.shields.io/github/v/release/trowverse/trowguard?label=rilis&color=FF6A00)](https://github.com/trowverse/trowguard/releases/latest)
[![Jumlah unduhan](https://img.shields.io/github/downloads/trowverse/trowguard/total?label=unduhan&color=FF6A00)](https://github.com/trowverse/trowguard/releases)
[![Bintang](https://img.shields.io/github/stars/trowverse/trowguard?label=bintang&color=FF6A00)](https://github.com/trowverse/trowguard/stargazers)
![Windows 10 dan 11, 64-bit](https://img.shields.io/badge/Windows-10%20%7C%2011%20(64--bit)-0B0B0C)
![Harga: gratis](https://img.shields.io/badge/harga-gratis-0B0B0C)

[Tampilan](#tampilan) • [Kenapa ada](#kenapa-ada) • [Fitur](#fitur) • [Sebelum menekan GASPOL](#sebelum-menekan-gaspol) • [Keamanan dan privasi](#keamanan-dan-privasi) • [Diuji di laptop apa](#diuji-di-laptop-apa) • [Unduh dan pasang](#unduh-dan-pasang) • [Tanya jawab](#tanya-jawab) • [Catatan update](CHANGELOG.md)

<img src="gambar/ringkasan.png" alt="Halaman Ringkasan TROWGUARD: skor 88 dari 100, tombol GASPOL, serta angka CPU, RAM, GPU, dan disk" width="100%">

</div>

---

## Tampilan

<table>
<tr>
<td width="50%" valign="top"><img src="gambar/file-besar.png" alt="Daftar file besar, dari yang paling makan tempat"><br><b>File besar</b><br>File 100 MB ke atas, dari yang paling makan tempat. Kamu yang mencentang.</td>
<td width="50%" valign="top"><img src="gambar/folder-lama.png" alt="Daftar folder yang lama tidak berubah"><br><b>Folder lama</b><br>Folder yang isinya tidak berubah lebih dari 3 bulan, termasuk <code>node_modules</code> project lama. Di contoh ini totalnya tetap 420 MB, karena <code>node_modules</code> ada di dalam <code>project-lama</code> dan tidak dihitung dua kali.</td>
</tr>
<tr>
<td width="50%" valign="top"><img src="gambar/sisa-download.png" alt="Isi folder Download yang dikelompokkan"><br><b>Sisa download</b><br>Isi folder Download, dikelompokkan jadi installer, arsip, dan media.</td>
<td width="50%" valign="top"><img src="gambar/pengaturan.png" alt="Halaman Pengaturan dengan sakelar tiap fitur"><br><b>Pengaturan</b><br>Sakelar tiap fitur, dengan penjelasan apa yang dilakukannya.</td>
</tr>
</table>

Nama file di gambar hanya contoh.

## Kenapa ada

TROWGUARD dibuat Trowverse dari masalah sendiri: laptop kerja RAM 8 GB yang tidak bisa ditambah, RAM sering hampir penuh, dan mengetik ikut tersendat. Aplikasi pembersih yang ada sering mengunci fitur terbaiknya di versi berbayar. Di TROWGUARD tidak ada fitur yang dikunci.

Aplikasi tidak bisa menambah RAM. Yang membuat laptop lega adalah menutup atau menidurkan yang tidak dipakai, dan itu yang dibantu TROWGUARD.

| TROWGUARD melakukan | TROWGUARD tidak melakukan |
|---|---|
| Menunjukkan aplikasi yang paling memakan RAM dan CPU | Menjanjikan laptop jadi sekian kali lebih cepat |
| Menidurkan aplikasi latar yang menganggur | Menutup aplikasi kerjamu tanpa kamu pilih |
| Memindahkan cache ke karantina yang bisa dikembalikan | Mengunduh atau memasang apa pun sendiri |
| Mengukur hasil tiap kali GASPOL dipakai | Meminta hak admin |

## Fitur

### Bikin lega
- **GASPOL**: satu tombol untuk menidurkan aplikasi latar, merapikan RAM, memindahkan file sementara lama ke karantina, dan menyegarkan DNS. Kalau ekstensi Chrome terpasang, tab yang menganggur ikut dilepas. Aplikasi yang kamu buka 5 menit terakhir dilewati. Pengecualiannya aplikasi yang kamu pilih sendiri untuk ditidurkan: itu bisa tidur tak lama sesudah kamu pindah ke jendela lain. Hasilnya diukur dan ditampilkan.
- **Mode Siaga**: aplikasi yang 10 menit tidak dibuka ditidurkan. Aplikasinya tetap jalan, hanya mengalah, dan bangun begitu jendelanya dibuka. Kalau RAM lewat 90%, RAM aplikasi yang tidur ikut dirapikan. Awalnya mati, dan bisa dinyalakan di Pengaturan.
- **Mode Kerja**: tutup daftar aplikasi pilihanmu sekali klik sebelum mulai kerja. Kalau ada yang terdeteksi sedang dipakai render, TROWGUARD bertanya dulu. Tidak semua aplikasi render dikenali, jadi periksa daftarnya sebelum menekan.
- **Mode Render**: waktu CPU penuh dan kamu pindah ke aplikasi lain, render atau ekspor di latar diminta mengalah. Rendernya tidak dijeda, tapi bisa selesai lebih lama selama kamu memakai aplikasi lain.

### Cari penyebab
- **Ringkasan**: CPU, RAM, GPU, disk, dan internet, ditambah skor kondisi laptop beserta alasannya.
- **Aplikasi**: siapa yang memakan RAM dan CPU, lalu tutup atau tidurkan dari situ.
- **Kenapa tadi macet**: jam laptop tersendat dan aplikasi yang paling rakus waktu itu.
- **Cek Kesehatan**: periksa dulu, lihat daftarnya, baru pilih yang mau dibereskan.

### Bersih-bersih
- **Bersih Lengkap**: cache browser, aplikasi, dan alat developer per kategori. Yang diambil hanya cache dan file sementara, bukan login, cookie, atau bookmark. Semuanya masuk karantina dulu.
- **Bersih mingguan**: seminggu sekali, waktu laptop santai, file sementara yang lama dipindah ke karantina. Awalnya nyala, dan bisa dimatikan di Pengaturan.
- **Cari File Besar**: file besar, sisa download, dan folder lama. Yang kamu centang dipindah ke Recycle Bin.
- **Uninstaller**: copot aplikasi lewat uninstaller resminya, lalu periksa sisa foldernya. **Sisa folder itu bisa berisi login, bookmark, riwayat, atau project.** Kalau ragu, pilih Batal. Yang dipindah masuk karantina dulu.
- **Startup**: lihat dan atur aplikasi yang nyala bersama laptop.

### Info laptop
- **Spek Laptop**: CPU, keping RAM, GPU, disk, BIOS, dan versi Windows.
- **Widget kecil**: RAM dan CPU di jendela mungil, lengkap dengan tombol GASPOL.

### Tab Chrome (opsional)
Ekstensi kecil bisa melepas tab Chrome yang menganggur dari RAM. TROWGUARD tetap jalan penuh tanpanya. Cara memasangnya ada di [panduan ekstensi](panduan/EKSTENSI-CHROME.md).

## Sebelum menekan GASPOL

Aplikasi yang tidur tidak dimatikan, tapi mendapat giliran CPU paling akhir. Upload, unduhan, atau backup di aplikasi itu bisa melambat, dan sebagian situs bisa menganggap upload yang terlalu pelan sebagai putus. Ini juga berlaku untuk Mode Siaga.

TROWGUARD melewati aplikasi yang sedang bersuara, bekerja berat, atau terlihat memindahkan banyak data. Aplikasi backup, pengunduh, VPN, perekam layar, editor video, dan rapat online yang umum, seperti Google Drive, OneDrive, CapCut, Zoom, Teams, dan Discord, dikenali dari namanya dan juga dilewati. Waktu ada render atau CPU penuh, browser dan aplikasi chat yang umum, seperti WhatsApp, Telegram, dan Slack, dibangunkan dulu supaya sambungannya tidak mudah putus. Pengenalan ini tidak selalu tepat, terutama untuk aplikasi yang jarang dipakai orang, upload yang pelan, dan penyimpanan file yang pelan. Aplikasi yang kamu pilih sendiri untuk ditidurkan di halaman Aplikasi tetap ditidurkan walau namanya dikenali, kecuali sedang bersuara atau terlihat memindahkan banyak data.

Untuk tab Chrome, ekstensinya memeriksa upload dulu. Tab yang terdeteksi sedang upload, atau selesai upload kurang dari 2 menit, tidak dilepas. Selama upload deras sampai 2 menit sesudahnya, GASPOL tidak melepas tab sama sekali, tapi langkah lainnya tetap jalan. Sebagian situs memakai cara upload yang bisa tidak terdeteksi, terutama kalau pelan atau baru mulai.

Kalau ada upload atau backup penting:

- Tunggu sampai selesai sebelum menekan GASPOL.
- Kalau tidak bisa menunggu, biarkan jendela aplikasinya di depan. Untuk upload di Chrome, tabnya juga harus yang sedang terbuka. Menyematkan tab hanya mencegah tabnya dilepas, Chrome-nya tetap bisa ditidurkan.
- Kalau GASPOL sudah telanjur ditekan, klik **Bangunkan latar**. Kalau Mode Siaga kamu nyalakan, matikan terpisah di Pengaturan.

## Keamanan dan privasi

- Proses inti Windows dan program yang jalan dari folder Windows dikunci, jadi tidak bisa ditutup dari TROWGUARD. Pengecualiannya WebView2, mesin tampilan yang dipakai aplikasi seperti WhatsApp: ia dianggap bagian dari aplikasinya dan ikut ditutup bersamanya. Aplikasi bawaan yang terpasang di luar folder Windows diperlakukan seperti aplikasi biasa.
- Antivirus yang umum juga dikunci, dikenali dari nama programnya: Microsoft Defender, Avast, AVG, Avira, Bitdefender, ESET, Kaspersky, Malwarebytes, McAfee, Norton, Smadav, dan beberapa lainnya. Antivirus yang tidak ada di daftar itu bisa belum dikenali.
- Aplikasi hanya ditutup kalau kamu yang memilih. Tab Chrome hanya dilepas sesudah kamu klik tombol **GASPOL** atau **Matiin dulu**.
- Isi file tidak dibaca oleh Cari File Besar. Yang dibaca hanya nama, ukuran, dan tanggalnya.
- Catatan TROWGUARD disimpan di laptopmu dan tidak dikirim ke Trowverse. Yang keluar ke internet dari TROWGUARD hanya dua hal di bawah ini.
- Waktu upload sedang deras, TROWGUARD mengirim ping kosong ke `1.1.1.1` untuk tahu internetnya penuh atau tidak. Kalau penuh, muncul peringatan yang hilang sendiri sesudah upload reda.
- Sekali sehari TROWGUARD menanyakan nomor versi terbaru ke halaman rilis di GitHub. Data laptopmu tidak ikut dikirim, tapi GitHub melihat alamat IP-mu seperti waktu kamu membuka situsnya. Tidak ada yang diunduh atau dipasang sendiri. Matikan lewat sakelar **Kabar versi baru** di Pengaturan.
- Ekstensi Chrome yang opsional tidak mengirim apa pun ke internet. Ia hanya bicara dengan TROWGUARD di laptopmu. Rinciannya di [panduan ekstensi](panduan/EKSTENSI-CHROME.md).

## Diuji di laptop apa

TROWGUARD dipakai dan diuji langsung di laptop kerja pembuatnya:

| | |
|---|---|
| **Prosesor** | AMD Ryzen 5 5500U, 6 inti dan 12 thread |
| **RAM** | 8 GB, terbaca 7,4 GB di Windows |
| **Grafis** | AMD Radeon bawaan prosesor |
| **Windows** | Windows 11 Home Single Language |

Hasil uji calon versi 2.0.0 pada 30 Desember 2026:

- Satu video selesai dirender, walau RAM sempat 100% dan CPU sempat mentok.
- Upload ke Google Drive, YouTube, Facebook, dan TikTok selesai tanpa putus. Tab uploadnya dibiarkan terbuka di depan.
- Notifikasi WhatsApp tetap muncul waktu render, saat RAM 87 sampai 93%.
- TROWGUARD sendiri terlihat memakai di bawah 20 MB RAM.

Yang belum diuji: upload di tab yang ditinggal di belakang, notifikasi aplikasi chat lain waktu render, dan rapat online sesudah GASPOL.

Ini baru satu laptop, jadi hasil di laptopmu bisa berbeda. Kalau kamu mencobanya di laptop lain, ceritakan hasilnya di [Issues](https://github.com/trowverse/trowguard/issues/new/choose) lewat formulir "Hasil uji di laptop lain".

## Unduh dan pasang

1. Buka [rilis terbaru](https://github.com/trowverse/trowguard/releases/latest), lalu unduh `TROWGUARD-Setup-2.0.0.exe`.
2. Jalankan filenya. Kalau muncul "Windows protected your PC", klik **More info**, periksa nama filenya, lalu klik **Run anyway**.
3. Di halaman pembuka, klik **Lanjut**.
4. Di halaman lokasi, klik **Lanjut** lagi. Lokasinya tidak perlu diubah.
5. Pilih tambahan yang kamu mau, misalnya **Nyala bersama Windows**, lalu klik **Instal**.
6. Tunggu sampai selesai, lalu klik **Selesai**.

Langkah yang sama dengan gambar ada di [panduan pasang (PDF)](panduan/Panduan-Pasang-TROWGUARD.pdf).

Butuh Windows 10 atau 11 versi 64-bit. Peringatan di langkah 2 muncul karena installernya belum punya tanda tangan digital.

<details>
<summary><b>Memeriksa keaslian file dengan SHA-256</b></summary>

Buka PowerShell, lalu jalankan:

```powershell
Get-FileHash "$env:USERPROFILE\Downloads\TROWGUARD-Setup-2.0.0.exe" -Algorithm SHA256
```

Hasilnya harus sama dengan kode di halaman rilis:

```
4789e5ef9a32036223190f9e56b4ec7e8ca43a019c8f7c8b003ca111d4ab0f3b
```

Kalau berbeda, jangan dijalankan. Hapus filenya dan unduh lagi dari halaman rilis.

</details>

## Tanya jawab

**Kenapa penyimpanan belum lega sesudah Bersih Lengkap?**
Filenya masih ada di karantina supaya bisa dikembalikan. Penyimpanan baru lega sesudah isi karantina dihapus permanen.

**Jendelanya sudah ditutup, kenapa masih jalan?**
TROWGUARD tetap jaga dari ikon perisai di dekat jam. Klik kanan ikonnya lalu pilih Keluar untuk berhenti total.

**Tombol Run anyway tidak ada.**
Mungkin Smart App Control di Windows 11 sedang nyala. Fitur itu [tidak bisa dikecualikan untuk satu aplikasi](https://support.microsoft.com/en-us/topic/what-is-smart-app-control-285ea03d-fa88-4d56-882e-6698afdb7003). Jangan matikan perlindungannya hanya demi TROWGUARD.

**Cara mencopotnya?**
Lewat Setelan Windows, di daftar aplikasi terpasang. Kamu akan ditanya apakah data dan isi karantina ikut dihapus.

## Lapor bug dan usul fitur

Buka [Issues](https://github.com/trowverse/trowguard/issues/new/choose) dan pilih formulirnya. Tutupi nama pengguna dan data pribadi di gambar sebelum mengirim, karena Issues bisa dibaca semua orang.

Kalau TROWGUARD membantu, bintang di repo ini membantu orang lain menemukannya.

## Lisensi

Gratis dipakai. Kode sumbernya tidak dibuka, dan repo ini hanya berisi penjelasan, gambar, dan installer di halaman rilis. Ketentuannya ada di [LISENSI.md](LISENSI.md).

Tampilannya dibuat dengan [Slint](https://slint.dev). Komponen lain yang dipakai ada di [daftar komponen pihak ketiga](KOMPONEN-PIHAK-KETIGA.md).
