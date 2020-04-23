Aplikasi yang akan kita buat adalah aplikasi buku alamat yang memenuhi fungsional dasar CRUD (Create, Read, Update, Delete) data. Aplikasi Buku Alamat tersimpan dalam perangkat lokal dan dijalankan melalui aplikasi browser yang tersedia (Chrome, Mozila, Safari). Aplikasi tersebut akan berkomunikasi dengan data yang tersedia pada server melalui aplikasi PHP. (Yang belum ada ditambahkan)

1. Pembuatan desain UI seperti tampilan adalah menggunakan komponen-komponen pada Material Desain. Pada kasus ini kita belum menggunakan skema otentikasi. Artinya, pengguna tidak memerlukan login terlebih dahulu untuk dapat menggunakan aplikasi.
2. aktifin terlebih dahulu cmd kalian, bisa di cek di controll panel 

   ![satu](https://user-images.githubusercontent.com/62320472/80136967-b255a000-85cc-11ea-9c3f-b12390a08fb2.png)

3.Memulai Angular 

   ![dua](https://user-images.githubusercontent.com/62320472/80136945-a79b0b00-85cc-11ea-8243-c82d0f783064.png)

4. Tampilan Angular

   ![tiga](https://user-images.githubusercontent.com/62320472/80136983-b97cae00-85cc-11ea-9f9c-d1b6739a9925.png)

5. Memasang Template 

   ![empat](https://user-images.githubusercontent.com/62320472/80136957-a9fd6500-85cc-11ea-9d1e-bdb5021c3eb9.png)

6. Memasukkan modul komponen Material Desain kedalam modul app.module.ts 
7. Memasukkan komponen desain pada app.component.html 
8. Membuat desain UI 
9. Membuat Toolbar 
tambahkan CSS pada file app.component.css 
Tambahkan modul komponen Button pada app.module.ts
10. Membuat Card Daftar alamat
11. Dialog penambahan alamat

    ![lima](https://user-images.githubusercontent.com/62320472/80136963-aff34600-85cc-11ea-9593-76cba4a92a42.png)
    ![enam](https://user-images.githubusercontent.com/62320472/80136961-acf85580-85cc-11ea-8e6b-0f2b7f29b393.png)
12. Dialog detail alamat

    ![tujuh](https://user-images.githubusercontent.com/62320472/80136986-bbdf0800-85cc-11ea-81ef-63d20106c943.png)

    
13. Membuat Dialog Edit Data
14. Komunikasi Angular dengan Server
15. Membuat API 

    ![database](https://user-images.githubusercontent.com/62320472/80136924-a073fd00-85cc-11ea-8b07-f9d776639309.PNG)

     ![sql](https://user-images.githubusercontent.com/62320472/80136978-b71a5400-85cc-11ea-9459-e57e82485d2a.PNG)

     ![delapan](https://user-images.githubusercontent.com/62320472/80136936-a4a01a80-85cc-11ea-9a26-d20e59f5042d.png)

     ![sembilan](https://user-images.githubusercontent.com/62320472/80136973-b4b7fa00-85cc-11ea-8fdf-b181021f8bd3.png)

menggunakan Codeigniter Pada tahab ini anda sudah mempunya xampp untuk mengaktifkan Apache dan MySQL API (Application Programming Interface) ini digunakan untuk media komunikasi antara aplikasi Angular dengan database. Hal ini dilakukan karena Angular tidak dapat berkomunikasi secara langsung dengan SQL database yang ada pada server. API bertugas untuk mengambil, menyimpan, memperbarui, atau menghapus data dari database jika ada permintaan dari aplikasi angular untuk kemudian memberikan respon kepada aplikasi Angular tentang permintaan yang dikirim.
16. Menampilkan Data Server
17. Menambahkan Data Baru
18. Memperbarui Data Untuk memperbarui data, kita akan menggunakan desain UI yang sama dengan fungsi penambahan data. Kita akan melakukan modifikasi pada file tambah-alamat.component.ts sehingga dapat berfungsi juga untuk melakukan pembaruan data. Lakukan langkah berikut
19. Menghapus Data
20. Mendistribusikan Aplikasi ke Website