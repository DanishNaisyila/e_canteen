### NAMA  : DANISH NAISYILA AZKA
### NIM   : 362458302098
### KELAS : TRPL-2D

## <h1 align="center">LAPORAN PRAKTIKUM MENGENAI E-CANTEEN POLIWANGI</h1>
    Kita empelajari cara mengintegrasikan aplikasi Flutter dengan layanan Cloud Firestore, yaitu database NoSQL milik Firebase. Melalui studi kasus E-Canteen Poliwangi, mahasiswa akan memahami perbedaan konsep SQL dan NoSQL, melakukan konfigurasi Firebase, serta menerapkan proses read dan write data secara real-time ke Firestore. Praktikum ini menjadi dasar penting dalam pengembangan aplikasi mobile modern yang membutuhkan koneksi cloud dan pembaruan data otomatis.

## PENGERJAAN
1. Membuat proyek Flutter baru dengan nama e-canteen.
2. Masuk ke Firebase Console, pilih Add Project, lalu beri nama e-canteen-nim-nama.
3. Setelah project Firebase dibuat, jalankan perintah dart pub global activate flutterfire_cli untuk mengaktifkan FlutterFire CLI.
4. Lanjutkan dengan menjalankan flutterfire configure untuk menghubungkan project Flutter dengan Firebase.
5. Tambahkan dependency firebase_core, cloud_firestore, dan intl ke dalam proyek melalui perintah:
flutter pub add firebase_core cloud_firestore intl.
6. Kemudian jalankan flutter pub get untuk mengambil seluruh package yang diperlukan.
7. Membuat collection menus dengan field:
    * name (String)
    * price (Number)
    * category (String)
    * isAvailable (Boolean)
8. Hasil tampilan pertama aplikasi
![alt text](<assets/Screenshot 2025-12-01 205838.png>)

9. Hasil tampilan jika kita klik tombol pesan
![alt text](<assets/Screenshot 2025-12-01 210007.png>)

10. Hasil tampilan jika kita ingin menulis pesanan
![alt text](<assets/Screenshot 2025-12-01 210022.png>)

11. Hasil tampilan jika kita sudah memesan sesuatu, maka dia akan memberi pesan "Pesanan Berhasil dikirim" 
![alt text](<assets/Screenshot 2025-12-01 210104.png>)

## KESIMPULAN
    Kita berhasil membuat aplikasi pemesanan makanan yang terhubung dengan Firebase, sehingga data menu dan pesanan dapat dikelola secara real-time melalui Cloud Firestore.