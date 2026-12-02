# Desktop TV — Launcher Android TV bergaya Windows 11

Kotlin + Jetpack Compose for TV. Navigasi penuh dengan D-pad remote.

## Fitur
- **Desktop**: wallpaper + ikon semua aplikasi, mengalir ke bawah lalu ke kolom berikutnya.
- **Taskbar**: tombol Start, kotak Cari, dan **hanya aplikasi favorit**; cuaca mini di kiri, tray (Wi-Fi/Ethernet, volume) + jam + tanggal di kanan.
- **Start Menu**: pencarian, "Disematkan" (favorit), "Semua aplikasi", tombol Pengaturan.
- **Pengaturan cepat** (klik tray): Wi-Fi, Bluetooth, Layar, Suara, Penyimpanan, Semua pengaturan, dan volume.
- **Widget cuaca** (Open-Meteo): kondisi, suhu, terasa, lembap, angin, peluang hujan, per jam, 5 hari.
- **Widget jadwal sepakbola**: Premier League, La Liga, Serie A, Bundesliga, Ligue 1, Champions League, Liga 1. Skor live, jadwal, hasil terbaru, logo tim.
- **Ukuran widget menyesuaikan layar** (mode Otomatis), atau pilih Kecil / Sedang / Besar lewat menu widget.
- **IPTV Player** (Fitur yang memungkinkan anda untuk menonton TV dengan format m3u8 dan sejenisnya)

## Kontrol remote
| Aksi | Hasil |
|---|---|
| OK pada ikon | Buka aplikasi |
| **Tahan OK** pada ikon | Menu: sematkan/lepas dari taskbar, geser urutan, info, copot pasang |
| OK pada widget cuaca | Menu: ganti kota, ukuran, muat ulang |
| Tombol ⋯ pada widget sepakbola | Menu: ukuran, muat ulang |
| Back | Tutup Start Menu / panel / menu |
| Home | Kembali ke desktop |

Favorit awal diisi otomatis dari aplikasi populer yang terpasang (YouTube, Netflix, dll.), lalu bisa diubah bebas.

## Pasang
1. Pasang ke TV lewat ADB:
   ```
   adb connect <IP-TV>:5555
   ```
2. Tekan Home di TV, pilih **Desktop TV**, lalu "Selalu". Jika TV tidak menawarkan pilihan launcher, atur lewat Pengaturan → Aplikasi → Aplikasi default → Layar utama (nama menu beda per merek; sebagian Google TV tidak mengizinkan mengganti launcher).

## Catatan penting
- **Data sepakbola** memakai endpoint publik ESPN yang **tidak resmi** (bentuk data bisa berubah tanpa pemberitahuan). Saya belum bisa menguji respons aslinya dari lingkungan ini. Sumber lain yang saya periksa, TheSportsDB gratis, hanya memberi 1 pertandingan per liga sehingga tidak cukup. Jika ingin sumber resmi, ganti isi `FootballRepository.fetch` dengan football-data.org (perlu API key gratis).
- Wallpaper dan logo Start digambar sendiri lewat kode (bukan aset Microsoft). Font memakai sans-serif sistem.
- Emoji cuaca bergantung pada font emoji di TV; bila tampil kotak, ganti `WeatherFormat.kt` dengan ikon sendiri.
- Tidak menyediakan playlist m3u8 ataupun xtream code, silahkan cari sendiri dan gunakan playlist resmi agar tidak melanggar aturan

# Silahkan Download dan pasang di TV anda gunakan dengan bijak! 
# Segala sesuatu yang timbul setelah anda menginstall aplikasi ini bukan tanggung jawab kami 
