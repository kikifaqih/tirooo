# SweetChoco — Website Katalog & Pemesanan WhatsApp (PWA)

Website statis responsif untuk SweetChoco, usaha pisang coklat dan minuman segar. Dibuat dengan HTML, CSS, dan JavaScript murni.

## Fitur

- Homepage, katalog, Tentang Kami, dan Kontak dengan identitas visual SweetChoco.
- Katalog Pisang Coklat, Minuman, dan Bundling / Paket Hemat.
- Pencarian dan filter kategori serta label produk (tanpa urutan terbaru/terlama).
- Jam digital real-time menggunakan zona waktu WIT (Asia/Jayapura), lengkap dengan tanggal dan status toko.
- Klik kartu produk untuk membuka detail dengan dua aksi: **Beli Sekarang** (langsung ke checkout) dan **Tambah ke Keranjang**.
- Variasi topping hanya untuk produk Pisang Coklat; topping dan harga dapat diatur admin.
- Level es hanya untuk produk Minuman dan Bundling; pilihan level es dapat diatur admin.
- Opsi kemanisan dan tingkat kepahitan kopi pada produk minuman yang sesuai.
- Dashboard admin untuk tambah/edit/hapus produk, stok, label produk (misalnya BEST SELLER, NEW, PROMO, COMING SOON), status tersedia, dan foto.
- Pembuatan bundling dengan memilih item dan kuantitas, lalu memberi potongan harga dalam persen atau nominal. Harga paket dihitung otomatis dari harga komponen setelah diskon.
- Jadwal pengantaran: pembeli dapat memilih antar sekarang atau menentukan tanggal dan jam. Jadwal lampau ditolak saat checkout.
- Jam operasional setiap hari (default 09.00–00.00 WIT) dapat diubah admin. Di luar jam buka, halaman menampilkan pop-up toko tutup dengan hitung mundur; checkout dan pintasan WhatsApp dibatasi sampai toko buka.
- Checkout pengantaran meminta pilihan kecamatan Ternate Tengah, Ternate Utara, atau Ternate Selatan, lalu detail alamat manual. Admin dapat mengatur ongkir masing-masing kecamatan. Bila tarif belum diatur, ongkir menunggu konfirmasi admin.
- Checkout tanpa akun yang menyusun pesan WhatsApp otomatis.
- Tombol pintasan WhatsApp, GoFood/Gojek, dan Instagram pada halaman Kontak.
- PWA dengan `manifest.json`, ikon 192/512, service worker, dan cache app shell untuk dukungan penggunaan offline terbatas.

## Cara menjalankan

1. Ekstrak ZIP ke sebuah folder.
2. Buka `index.html` di browser untuk melihat versi lokal. Untuk pengujian PWA gunakan HTTPS atau server localhost.
3. Untuk GitHub Pages, unggah seluruh isi folder `sweetchoco-website` ke repository project site yang sesuai.
4. Buka website di Chrome Android, lalu pilih **Install app / Instal aplikasi** dari menu Chrome jika opsi tersebut tersedia.

## Link toko

- WhatsApp admin: `6282399364490`
- GoFood: pintasan “Kami juga tersedia di Gojek” tersedia pada bagian Kontak.
- Instagram: `@sweetchooccoo` tersedia pada bagian Kontak.

## Dashboard admin demo

Tautan **Admin** berada di bagian footer.

- Username: `admin`
- Password: `sweet123`

Di dashboard, admin dapat mengatur produk dan stok, mengubah label, mengelola daftar topping dan level es, membuat bundling baru dengan komponen dan diskon, mengatur jam buka/tutup WIT, serta mengatur tarif ongkir untuk ketiga kecamatan. Harga bundling baru dihitung dari harga semua komponen dikurangi diskon yang dipilih.

## Catatan penting untuk operasional

Versi ini tetap merupakan **frontend statis/demo tanpa backend**. Login demo, katalog, foto yang diunggah, pengaturan topping/level es, stok, dan tarif ongkir per area disimpan di `localStorage` perangkat/browser masing-masing. Data admin belum terlindungi autentikasi server dan tidak tersinkron antarperangkat. Stok bundling dikelola sebagai stok paket mandiri dan tidak otomatis mengurangi stok produk komponen.

PWA memberi cache app shell dan halaman bisa dibuka offline, tetapi pemesanan WhatsApp, GoFood, dan Instagram membutuhkan koneksi internet. Saat ada versi website baru, service worker versi baru akan mengganti cache lama.

Untuk pemakaian bisnis sungguhan, langkah berikutnya adalah menambahkan backend/database, autentikasi admin sisi server, stok terpusat, dan pencatatan pesanan.

## Struktur folder

- `index.html` — markup halaman, modal produk, keranjang, checkout, dan dashboard.
- `styles.css` — desain responsif.
- `app.js` — katalog, keranjang, zona waktu WIT, jam operasional, WhatsApp, variasi, bundling, checkout kecamatan, admin.
- `manifest.json` — metadata PWA.
- `sw.js` — cache app shell dan fallback offline.
- `assets/` — logo, foto produk, dan ikon aplikasi.


## Pengaturan tarif ongkir

Di dashboard admin, isi tarif untuk Ternate Tengah, Ternate Utara, dan Ternate Selatan. Tarif yang dikosongkan ditandai menunggu konfirmasi admin di checkout. Tidak ada nominal ongkir bawaan karena tarif resmi belum diberikan. Perhatikan bahwa versi statis ini menyimpan tarif pada browser admin saja; agar pengaturan tampil otomatis pada semua perangkat pelanggan, website perlu dihubungkan ke backend/database bersama.


## Pembaruan versi ini
- Header navigasi tetap menempel di bagian atas saat halaman digulir.
- Gambar utama hero menggunakan file `assets/hero-sweetchoco.webp`, berasal dari logo tulisan SweetChoco yang diberikan pemilik.
- Animasi scroll menggunakan IntersectionObserver dengan fallback berbasis posisi viewport untuk Safari/iOS.
- Tombol **Beli Sekarang** membuat checkout langsung tanpa menambah item ke keranjang.
- Di keranjang, pembeli dapat memilih item mana saja yang akan di-checkout; hanya item terpilih yang dikirim ke WhatsApp.
- Rincian checkout dan pesan WhatsApp menyertakan harga dasar, biaya tiap topping, level es, tingkat kemanisan, tingkat kepahitan kopi, isi paket, jumlah, dan total item.
- Katalog hanya menampilkan filter label (filter urutan terbaru/terlama dihapus).
- Jam digital, hitung mundur toko tutup, penjadwalan pengantaran, serta jam jadwal menggunakan WIT.
- Versi cache PWA dinaikkan ke `sweetchoco-pwa-v5` agar browser meminta aset terbaru setelah deployment.

Pengaturan ongkir tidak diberi nominal bawaan karena tarif aktual belum diberikan; silakan isi melalui dashboard admin.
