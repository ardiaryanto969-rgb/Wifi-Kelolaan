# WiFi Manager Offline (Android Java)

Aplikasi Android sederhana untuk mencatat pelanggan WiFi secara lokal (SQLite), menampilkan tagihan, membuka WhatsApp dengan pesan tagihan, dan mencatat pembayaran.

## Cara kerja tagihan
- Pelanggan baru langsung mendapat tagihan bulan berjalan sebesar biaya bulanan.
- Saat aplikasi dibuka, sistem memeriksa bulan berjalan.
- Jika sudah berganti bulan, biaya bulanan ditambahkan satu kali untuk setiap pelanggan.
- Tunggakan bulan sebelumnya tetap dibawa ke total tagihan.
- Saat tombol **Sudah bayar** ditekan dan dikonfirmasi, saldo tagihan menjadi Rp0 dan pembayaran dicatat di tabel lokal.
- Saat bulan berikutnya dimulai, tagihan baru ditambahkan lagi.

## Membuka proyek
1. Ekstrak ZIP.
2. Buka Android Studio, pilih **Open**, lalu pilih folder `WiFiManagerOffline`.
3. Tunggu Gradle Sync selesai. Gunakan JDK 17 dan Android Gradle Plugin 8.7.3.
4. Sambungkan HP Android dengan USB debugging aktif, lalu tekan Run.
5. Aplikasi tidak memerlukan izin internet atau server. Tombol WhatsApp membuka tautan `wa.me` melalui aplikasi yang terpasang.

## Catatan penting
- Data tersimpan di penyimpanan aplikasi pada HP. Uninstall aplikasi atau hapus data aplikasi dapat menghapus data pelanggan.
- Buat backup rutin sebelum mengganti HP. Fitur ekspor/backup belum disertakan pada versi awal ini.
- Tagihan bulan baru dibuat saat aplikasi dibuka pada bulan baru (bukan alarm saat aplikasi tertutup). Karena itu, saat pertama kali dibuka pada tanggal 1 atau sesudahnya, sistem langsung membuat tagihan bulan baru.
- Jika pembayaran dilakukan sebagian, versi awal ini hanya mendukung pelunasan penuh dengan tombol **Sudah bayar**.
