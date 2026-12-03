# Desktop TV — Launcher Android TV bergaya Windows 11 💻

![Desktop TV, Windows 11 Style](images/banner.png)

📺 Launcher untuk Android TV yang tampil seperti Windows 11. Dibuat dengan Kotlin dan Jetpack Compose for TV, dan bisa dikendalikan penuh dengan D-pad remote.

> Proyek hobi, tidak berafiliasi dengan Microsoft. "Windows" hanya menggambarkan gaya tampilannya.

## ✔️ Fitur
- **Desktop**: wallpaper dan ikon semua aplikasi, mengalir ke bawah lalu ke kolom berikutnya.
- **Taskbar**: tombol Start, kotak Cari, aplikasi favorit, cuaca mini di kiri, tray (Wi-Fi/Ethernet, volume dengan persentase), jam, dan tanggal di kanan. Tombol **^** membuka menu pengaturan tambahan.
- **Start Menu**: pencarian, "Disematkan" (favorit), "Semua aplikasi", dan tombol Pengaturan.
- **Pengaturan cepat** (klik tray): Wi-Fi, Bluetooth, Layar, Suara, Penyimpanan, semua pengaturan, dan volume.
- **Salam dan jam** dengan font tulisan tangan, plus kartu **jadwal sholat** dan kalender Hijriyah.
- **Adzan**: otomatis pada waktu sholat yang kamu pilih, dengan suara Subuh terpisah. Bisa berbunyi saat TV standby atau sedang di aplikasi lain, dan bisa dimatikan.
- **Widget cuaca** (Open-Meteo): kondisi, suhu, terasa, lembap, angin, peluang hujan, per jam, dan 5 hari.
- **Widget sepakbola** dengan tiga tab:
  - **Hari ini**: jadwal dan skor laga dari semua liga yang tersedia, liga tim favoritmu di atas, plus stasiun TV yang menyiarkan (bila tersedia).
  - **Tim saya**: hasil terakhir dan laga berikutnya, lengkap dengan peringkat. Bisa memilih **sampai 3 tim favorit** dari liga mana pun.
  - **Klasemen**: tabel liga tim favoritmu, lengkap dengan logo tim.

  Liga yang tersedia: Premier League, La Liga, Serie A, Bundesliga, Ligue 1, Champions League, dan BRI Super League.
- **Widget bisa dimatikan** satu per satu (cuaca, muslim, sepakbola), dan latarnya dibuat transparan agar wallpaper tetap terlihat.
- **Kustomisasi TV lewat HP-mu!** 📱 karena mengetik dengan remote begitu merepotkan, TV menampilkan sebuah alamat dan PIN; buka alamat itu di browser HP (satu Wi-Fi dengan TV), yang bisa kamu lakukan adalah:
  - **Kirim link playlist M3U, akun Xtream, atau file M3U** langsung dari HP, dengan tempel (paste) atau pilih file.
  - **Ganti wallpaper** dengan foto dari galeri HP. Fotonya otomatis diperkecil agar ringan, dan bisa dikembalikan ke wallpaper bawaan kapan saja.
  - **Tidak perlu aplikasi tambahan di HP.** Datanya hanya lewat jaringan rumahmu, dilindungi PIN 4 angka acak yang dibuat setiap dialog input dibuka, dan halaman inputnya hanya aktif selama dialog itu terbuka di TV.
- **IPTV Player**:
  - Mendukung HLS dan DASH, termasuk ClearKey dan Widevine.
  - Playlist dari **link M3U, akun Xtream, file, atau kiriman dari HP**.
  - **Banyak playlist**: tiap playlist bisa diaktifkan, dimatikan, disegarkan, atau dihapus sendiri.
  - Daftar saluran dua tingkat (saluran lalu grup), **favorit**, dan **pencarian**.
  - Sambung ulang otomatis saat siaran putus.
- **Pembaruan dalam aplikasi** dari halaman rilis, dengan pemeriksaan otomatis harian yang bisa dimatikan.

💡 **Tips:** untuk menambah aplikasi ke taskbar, **tekan dan tahan OK** pada ikonnya (di desktop atau Start Menu), lalu pilih **Sematkan ke taskbar**. Dari menu yang sama kamu juga bisa melepasnya atau menggeser urutannya.

## 🛰️ Persyaratan sistem

| | Kebutuhan |
|---|---|
| Sistem operasi | **Android TV / Google TV, Android 8.0 (API 26) atau lebih baru** |
| Perangkat | TV atau box Android TV yang mendukung launcher (`LEANBACK`), dengan remote berisi **D-pad** (atas, bawah, kiri, kanan, OK, Back) |
| Layar | Dirancang untuk **Full HD (1920×1080)**; resolusi lain tetap bisa dipakai, ukuran tampilan bisa sedikit berbeda |
| Memori | RAM **2 GB atau lebih** disarankan (belum diuji di perangkat 1 GB) |
| Penyimpanan | Beberapa puluh MB untuk aplikasi, ditambah ruang untuk wallpaper dan daftar putar IPTV |
| Internet | Diperlukan untuk cuaca, sepakbola, IPTV, dan pembaruan. Jam, jadwal sholat, dan adzan berjalan **tanpa internet** |
| Perangkat tambahan (opsional) | HP di jaringan Wi-Fi yang sama, untuk mengirim wallpaper, playlist IPTV, dan kunci API lewat halaman web dari TV |

☑️ **Sudah diuji di:** TV Coocaa (Android TV). Di merek lain mungkin ada perbedaan, terutama cara mengganti launcher bawaan dan perilaku saat TV standby. ☑️

⚠️ **Tidak didukung:** perangkat Android di bawah 8.0, serta HP dan tablet biasa (aplikasi ini dibuat untuk layar TV dan remote). ⚠️

## ⬇️ Unduh
Ambil APK terbaru di halaman rilis:

🚀 **https://github.com/riieltime/TVWindows-Release/releases** 🚀

## ✔️ Pasang
1. Unduh file `DesktopTV-v<versi>.apk` dari halaman rilis di atas.
2. Pasang ke TV, salah satu dari:
   - **Flashdisk**: salin APK ke flashdisk, colokkan ke TV, lalu buka lewat pengelola file.
   - **ADB**:
     ```
     adb connect <IP-TV>:5555
     adb install <nama_file.apk>
     ```
3. Tekan Home di TV, pilih **Desktop TV**, lalu "Selalu". Jika TV tidak menawarkan pilihan launcher, atur lewat Pengaturan → Aplikasi → Aplikasi default → Layar utama (nama menu beda per merek; sebagian Google TV tidak mengizinkan mengganti launcher).
4. Setelah terpasang, versi berikutnya bisa diperbarui langsung dari dalam aplikasi (lihat bagian *Pembaruan*).

## 🔐 Izin yang diminta
- **Internet dan status jaringan**: memuat cuaca, jadwal bola, dan siaran IPTV.
- **Layanan latar belakang (media) dan notifikasi**: memutar adzan saat TV standby atau saat membuka aplikasi lain.
- **Jalankan saat TV menyala**: memasang ulang alarm adzan setelah TV dihidupkan kembali atau aplikasi diperbarui.
- **Wake lock**: menjaga pemutaran adzan dan siaran tetap berjalan.
- **Pasang aplikasi dari sumber tidak dikenal**: hanya untuk fitur pembaruan dalam aplikasi, diminta saat pertama kali memperbarui.
- **Copot pasang paket**: menghapus aplikasi dari menu tahan OK.

## ✔️ Kontrol remote
| Aksi | Hasil |
|---|---|
| OK pada ikon | Buka aplikasi |
| **Tahan OK** pada ikon | Menu: sematkan/lepas dari taskbar, geser urutan, info, copot pasang |
| OK pada widget cuaca | Menu: ganti kota, ukuran, muat ulang |
| Kiri/kanan pada tab widget sepakbola | Pindah tab (Hari ini / Tim saya / Klasemen) |
| Tombol ^ di taskbar | Pengaturan TV, jaringan, IPTV, input, wallpaper & tampilan |
| Kiri saat memutar IPTV | Buka daftar saluran (tekan sekali untuk saluran, dua kali untuk grup) |
| Back | Tutup Start Menu / panel / menu |
| Home | Kembali ke desktop |

## 🔃 Pembaruan
Buka **^ → Tampilan & wallpaper → Periksa pembaruan**. Jika ada versi baru, tekan **Unduh & pasang** dan setujui pemasangan di layar. Pertama kali, TV akan meminta izin "pasang aplikasi dari sumber tidak dikenal" untuk Desktop TV. Android hanya memasang pembaruan yang ditandatangani dengan kunci yang sama, jadi file palsu akan ditolak.

## ⚠️ Catatan penting
- **Data sepakbola** memakai endpoint publik ESPN yang **tidak resmi**, sehingga bentuk datanya bisa berubah tanpa pemberitahuan. Untuk **BRI Super League**, data diambil dari situs resmi I.League dengan membaca halaman web, jadi bisa berhenti bekerja bila tampilan situsnya berubah.
- **Gemini (opsional)**: untuk laga mendatang yang tidak ada di ESPN maupun ileague.id, kamu bisa memasukkan kunci API Gemini gratis sendiri. Hasilnya dari pencarian web, bukan data resmi, dan bisa keliru.
- **Adzan saat standby** bergantung pada perilaku TV. Sebagian TV menidurkan sistem sepenuhnya saat mati dengan remote, dan alarm tidak bisa membangunkannya.
- **Wallpaper dan logo Start** digambar sendiri lewat kode (bukan aset Microsoft). Font salam dan jam memakai **Story Script** (SIL Open Font License); font lain memakai sans-serif sistem.
- **Emoji cuaca** bergantung pada font emoji di TV.
- **Tidak menyediakan playlist M3U maupun akun Xtream.** Cari sendiri dan gunakan playlist resmi atau yang memang boleh kamu tonton, agar tidak melanggar aturan.

## Terima kasih dan selamat mencoba
Windows 11 Style by **Riielt**
