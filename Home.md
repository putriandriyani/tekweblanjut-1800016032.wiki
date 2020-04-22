Aplikasi yang akan kita buat adalah aplikasi buku alamat yang memenuhi fungsional dasar CRUD (Create, Read, Update, Delete) data. Aplikasi Buku Alamat tersimpan dalam perangkat lokal dan dijalankan melalui aplikasi browser yang tersedia (Chrome, Mozila, Safari). Aplikasi tersebut akan berkomunikasi dengan data yang tersedia pada server melalui aplikasi PHP. (Yang belum ada ditambahkan)

1. Pembuatan desain UI seperti tampilan adalah menggunakan komponen-komponen pada Material Desain. Pada kasus ini kita belum menggunakan skema otentikasi. Artinya, pengguna tidak memerlukan login terlebih dahulu untuk dapat menggunakan aplikasi.
2. aktifin terlebih dahulu cmd kalian, bisa di cek di controll panel 
3.Memulai Angular 
4. Tampilan Angular
5. Memasang Template 
6. Memasukkan modul komponen Material Desain kedalam modul app.module.ts 
7. Memasukkan komponen desain pada app.component.html 
8. Membuat desain UI 
9. Membuat Toolbar 
tambahkan CSS pada file app.component.css 
Tambahkan modul komponen Button pada app.module.ts
10. Membuat Card Daftar alamat
11. Dialog penambahan alamat
12. Dialog detail alamat
13. Membuat Dialog Edit Data
14. Komunikasi Angular dengan Server
15. Membuat API menggunakan Codeigniter Pada tahab ini anda sudah mempunya xampp untuk mengaktifkan Apache dan MySQL API (Application Programming Interface) ini digunakan untuk media komunikasi antara aplikasi Angular dengan database. Hal ini dilakukan karena Angular tidak dapat berkomunikasi secara langsung dengan SQL database yang ada pada server. API bertugas untuk mengambil, menyimpan, memperbarui, atau menghapus data dari database jika ada permintaan dari aplikasi angular untuk kemudian memberikan respon kepada aplikasi Angular tentang permintaan yang dikirim.
16. Menampilkan Data Server
17. Menambahkan Data Baru
18. Memperbarui Data Untuk memperbarui data, kita akan menggunakan desain UI yang sama dengan fungsi penambahan data. Kita akan melakukan modifikasi pada file tambah-alamat.component.ts sehingga dapat berfungsi juga untuk melakukan pembaruan data. Lakukan langkah berikut
19. Menghapus Data
20. Mendistribusikan Aplikasi ke Website