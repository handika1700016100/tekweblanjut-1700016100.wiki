**Assalammualaikum wr wb...**

* =========================================
* Apa saja yang di butuhkan dan kita lakukan?
* Instalasi Angular (NodeJS).
* Memasang Template.
* Instalasi Codeigniter.
* Membuat DataBase Server.
* ==========================================



1. langkah pertama Instalasi Angular terlebih dahulu caranya ketik **ng new buku-alamat** pada command line (cmd) NodeJs jika menggunakan Windows seperti berikut lalu nanti ketik **Y**.

![1](https://user-images.githubusercontent.com/62321356/79971046-03c33980-84be-11ea-96ed-c405e5c278e7.png)


2. Nanti akan muncul pertanyaan Which stylesheet format would you like to use? Pilihlah **CSS** agar style desainnya menggunakan CSS.

![image](https://user-images.githubusercontent.com/62321356/79971702-e6db3600-84be-11ea-8702-fdaa8bc7efee.png)


3. Setelah selesai maka akan ada folder baru bernama buku-alamat. Masuk kedalam folder dengan cmd
Caranya **cd buku-alamat** setelah itu masuk ke server dengan cara **ng serve** seperti gambar berikut.

![image](https://user-images.githubusercontent.com/62321356/79974096-e47adb00-84c2-11ea-8c95-c75ade87cf44.png)


4. Setelah Compiled successfully. Buka browser lalu masuk localhost:4200. 

![4](https://user-images.githubusercontent.com/62321356/79974716-058ffb80-84c4-11ea-90af-4414c3dbc106.png)

5. File yang ada pada folder app  ialah Folder tersebut berisi beberapa file diantaranya:
 •	app-routing-module.ts untuk mengatur navigasi.
 •	app.component.css untuk membuat style desain user interface
 •	app.component.html untuk membuat desain user interface.
 •	app.component.spec.ts
 •	app.component.ts untuk menuliskan perintah-perintah program termasuk algoritma.
 •	app.module.ts file utama aplikasi untuk mengatur library-libary yang digunakan termasuk mengatur routing dan component yang digunakan.

![image](https://user-images.githubusercontent.com/62321356/79975181-c57d4880-84c4-11ea-8604-7fa25f27c067.png)

6. Selanjutnya Memasang Template, pada kesempatan ini kita dapat menggabungkan sistem Angular dengan beberapa framework user interface. Cara memasangnya dengan perintah :

![image](https://user-images.githubusercontent.com/62321356/79976088-49840000-84c6-11ea-818c-7baba2372af3.png)

Pastikan terminal sudah masuk ke folder project Angular yang sebelumnya sudah dibuat. Jika server sebelumnya masih berjalan, tekan Ctrl+C untuk menghentikan server Angular yang berjalan.


7. Lalu akan muncul pilihan tema dan pilihlah sesuai selera kemudian klik enter > pilih Yes > kemudian pilih Yes lagi

![image](https://user-images.githubusercontent.com/62321356/79976412-c1eac100-84c6-11ea-8e58-457ab90f8075.png)

8. Selanjutnya mengedit Template yang sudah kita download tadi caranya: 
- kita buka file **app.module.ts** dan import material desain seperti pada program di bawah ini.

![image](https://user-images.githubusercontent.com/62321356/79976794-666d0300-84c7-11ea-836d-65b26389f693.png)

- Pada file **app.component.html** , ketikkan perintah seperti gambar di bawah ini.

![image](https://user-images.githubusercontent.com/62321356/79977119-eb581c80-84c7-11ea-8dcc-8b20c79e85ca.png)

- Selanjutnya membuat UI desingen catanya, Tambahkan CSS pada file **app.component.css** dengan kode berikut ini: 

![image](https://user-images.githubusercontent.com/62321356/79978492-36732f00-84ca-11ea-9f2e-f42ec93b45bc.png)

- Tambahkan modul komponen Button pada **app.module.ts **

![image](https://user-images.githubusercontent.com/62321356/79978800-aed9f000-84ca-11ea-8d89-3a3444d02952.png)

- Selanjutnya Tambahkan button pada **app.component.html** didalam Toolbar.

![image](https://user-images.githubusercontent.com/62321356/79979094-2ad43800-84cb-11ea-9ff4-039712bd9c45.png)

- Selanjutnya membuat Card Daftar Alamat, caranya dengan  Memasukkan komponen Card, List, dan Icon kedalam **app.module.ts** seperti gambar berikut:

![image](https://user-images.githubusercontent.com/62321356/79979344-95857380-84cb-11ea-8425-450bbea53c2f.png) 

- Selanjutnya desain card pada **app.component.html**. simpan gambar pada folder src/assets. Simpan dengan nama **avatar.png** agar gambar tersebut muncul sebagai avatar pada list yang dibuat.

![image](https://user-images.githubusercontent.com/62321356/79980502-6a038880-84cd-11ea-8254-d69a4e8a76fc.png)

- Selanjutnya membuat list menu, caranya dengan  memasukkan MatListModule kedalam **app.module.ts**.

![image](https://user-images.githubusercontent.com/62321356/79981023-307f4d00-84ce-11ea-815b-f32507c59f73.png)

- Selanjutnya kita tambahkan kode HTML pada file **app.component.html** yang sebelumnya sudah diberikan kode untuk menampilkan Card dan List. Tambahkan kode pada bagian berikut ini:

![image](https://user-images.githubusercontent.com/62321356/79981388-cadf9080-84ce-11ea-922e-d23c0a1a8a5f.png)

- Selanjutnya membuat Dialog penambahan Alamat, caranya Tambahkan modul MatDialog, MatFormField, dan MatInput pada **app.module.ts**

![image](https://user-images.githubusercontent.com/62321356/79981599-23af2900-84cf-11ea-8c0f-056b1f5df2e9.png)

- Selanjutnya Membuat Component baru untuk membuat desain dialog. Melalui terminal,tuliskan perintah berikut.

![image](https://user-images.githubusercontent.com/62321356/79981964-bc45a900-84cf-11ea-958c-a627c73582f2.png)

- Pada saat komponen baru dibuat, secara otomatis sistem Angular juga menambahkan kode baru pada **app.module.ts**. Kode baru tersebut adalah:

![image](https://user-images.githubusercontent.com/62321356/79982300-4988fd80-84d0-11ea-94bc-8be65d285eb9.png)

- Selanjutnya kita perlu menambahkan komponen tersebut pada atribut EntryComponents yang ada pada **app.module.ts**. 

![image](https://user-images.githubusercontent.com/62321356/79982510-a389c300-84d0-11ea-87fd-333be2997de9.png)

- Selanjutnya kita buat dialog tambah alamatnya caranya dengan  menambahkan alamat baru. Pada file **tambah-alamat/tambah-alamat.component.html**

![image](https://user-images.githubusercontent.com/62321356/79982696-eea3d600-84d0-11ea-9131-5ef5a150cdc0.png)
![image](https://user-images.githubusercontent.com/62321356/79982926-37f42580-84d1-11ea-8c06-ac3330056409.png)


- Selanjutnya berikan perintah untuk menampilkan dialog dengan cara menambahkan kode pada file **app.component.ts**.

![image](https://user-images.githubusercontent.com/62321356/79983085-77227680-84d1-11ea-91a9-f7445b0cda39.png)

- Selanjutnya Tambahkan perintah (click)="tambahAlamat()" pada file **app.component.html**.

![image](https://user-images.githubusercontent.com/62321356/79983490-0fb8f680-84d2-11ea-8a74-628241c04682.png)

- Selanjutnya membuat Dialog detail alamat, komponen baru dengan menuliskan perintah berikut ini pada terminal.
 Dengan cara : 

![image](https://user-images.githubusercontent.com/62321356/79999508-2f5a1a00-84e6-11ea-8c17-a85127af5b99.png)

- Tambahkan kode HTML berikut ini pada **detail-alamat.component.html**:
 
![image](https://user-images.githubusercontent.com/62321356/80000072-df2f8780-84e6-11ea-9a1f-bbbc6160a1c2.png)

- Tambahkan komponen **DetailAlamatComponent** pada EntryComponents dalam file **app.module.ts**, lalu tambahkan juga komponen **DetailAlamatComponent** pada **app.component.ts** dan buat juga fungsi untuk membuka dialognya.

![image](https://user-images.githubusercontent.com/62321356/80000844-dab79e80-84e7-11ea-9ee4-78d288bb1ca8.png)


- Panggil fungsi detailAlamat() melalui tombol DETAIL pada list menu.

![image](https://user-images.githubusercontent.com/62321356/80001108-32560a00-84e8-11ea-978a-cd6237d6ad17.png)

- **Membuat Dialog Konfirmasi Hapus Data**, serta membuat komponen dialog-konfirmasi menggunakan perintah berikut ini. 

![image](https://user-images.githubusercontent.com/62321356/80007843-08edac00-84f1-11ea-8166-2051979c8d3e.png)

- Menambahkan **DialogKonfirmasiComponent** pada atribut entryComponents pada file **app.module.ts**.
  Import komponen DialogKonfirmasiComponent pada **app.component.ts**

![image](https://user-images.githubusercontent.com/62321356/80008230-a9dc6700-84f1-11ea-9380-fed7754d6f24.png)
![image](https://user-images.githubusercontent.com/62321356/80008314-c9738f80-84f1-11ea-8715-b84e8e423251.png)
![image](https://user-images.githubusercontent.com/62321356/80008391-e4460400-84f1-11ea-871d-65fd2aea50ea.png)


- Beri kode HTML pada file **dialog-konfirmasi/dialog-konfirmasi.html**.

![image](https://user-images.githubusercontent.com/62321356/80008603-2a9b6300-84f2-11ea-81fa-c6fd9cb40cac.png)

- Menambahkan fungsi konfirmasi() pada **dialog-konfirmasi/dialog-konfirmasi.ts** untuk memberikan nilai true saat pengguna menekan tombol hapus.

![image](https://user-images.githubusercontent.com/62321356/80008914-8a920980-84f2-11ea-95ad-4e0ab8569b15.png)

- **Membuat Dialog Edit Data**, menggunakan Codeigniter yang sudah dikonfirgurasi agar dapat digunakan untuk keperluan pembuatan API. Unduh file dari repositori github https://github.com/faridsurya/restapi_codeigniter3. Setelah selesai download, maka Ekstrak dan pindahkan pada folder htdocs pada XAMPP. Ubah nama folder menjadi **rest-api**.

![image](https://user-images.githubusercontent.com/62321356/80009255-0429f780-84f3-11ea-984f-09465cecd9f3.png)

- Selanjutnya kita atur koneksi http angularnya pada **app.module.ts** seperti berikut:

![image](https://user-images.githubusercontent.com/62321356/80009591-7d294f00-84f3-11ea-830f-bf81d7fd7a98.png)
![image](https://user-images.githubusercontent.com/62321356/80009625-86b2b700-84f3-11ea-8241-340564ee82b0.png)

- Berikutnya adalah membuat **api.service.ts** dengan menjalankan perintah berikut:

![image](https://user-images.githubusercontent.com/62321356/80009852-d3968d80-84f3-11ea-93d7-c2938caf7b7d.png)

- Tuliskan kode berikut ini pada file **api.service.ts**.

![image](https://user-images.githubusercontent.com/62321356/80010036-0771b300-84f4-11ea-8f32-a47edd1b5d8b.png)

- Selanjutnya membuat **fungsi** pada **api.service.ts**. caranya sebagai berikut.

![image](https://user-images.githubusercontent.com/62321356/80010330-79e29300-84f4-11ea-8729-9d1fbbc79ae9.png)

- Setelah itu, memanggil** data pada server** melalui komponen **app.component.ts**. catanya sebagai berikut.

![image](https://user-images.githubusercontent.com/62321356/80010555-c75f0000-84f4-11ea-88aa-d19ec1c61eac.png)

- Service yang dipanggil pada fungsi tersebut adalah fungsi status() yang memanggil data dari server 
   http://localhost/rest-api/index.php/api/status.
  Jalankan aplikasi Angular dan periksa halaman console pada browser. Fokus pada bagian Network dan perhatikan gambar 
   berikut apabila sudah benar maka akan seperti berikut

![image](https://user-images.githubusercontent.com/62321356/80010861-418f8480-84f5-11ea-9e25-1f869ec908a2.png)


- **Menyediakan Data pada API**
Langkah selanjutnya membuat database yang akan di tampilkan nanti yakni:

Buka aplikasi Phpmyadmin melalui browser dengan alamat localhost/phpmyadmin. Buatlah database baru dengan nama buku_alamat, dan table dengan nama alamat seperti gambar berikut, apabila sudah selesai maka insertkan script brikut INSERT INTO `alamat` (`id`, `nama`, `hp`, `email`, `alamat`, `kota`, `propinsi`,`kodepos`) VALUES (001, 'Hasanuddin', '0868393826', 'hasanudin@gmail.com', 'Jl. Kenangan No. 66 Umbulharjo', 'Yogyakarta', 'DIY','23456');

![image](https://user-images.githubusercontent.com/62321356/80011103-9206e200-84f5-11ea-85a8-8dfc3095c6c2.png)


- Kita buka file pada **application/config/database.php** dan isikan buku_alamat pada atribut database.

![image](https://user-images.githubusercontent.com/62321356/80011245-ced2d900-84f5-11ea-96cc-141a251a44a2.png)

- Buka file application/controllers/Api.php, lalu masukkan script seperti d bawah ini, underscore (_) adalah metode transmisi data via HTTP. 

Misalnya data_get() maka itu berarti fungsi tersebut dapat diakses melalui url 
http://localhost/rest-api/index.php/api/data dengan metode GET.

![image](https://user-images.githubusercontent.com/62321356/80011442-13f70b00-84f6-11ea-897a-7307da686f37.png)


- **Menampilkan Data pada Aplikasi Angular,** update file **api.service.ts** sehingga menjadi seperti kode berikut:

![image](https://user-images.githubusercontent.com/62321356/80011637-56204c80-84f6-11ea-9de2-cfe65746c084.png)

- Update file **app.component.ts**.

![image](https://user-images.githubusercontent.com/62321356/80011766-81a33700-84f6-11ea-8b5b-83fc8e912dd2.png)

- API Codeigniter sudah selanjutnya untuk memeriksa maka Jalankan aplikasi Angular dan periksa apakah data alamat yang disediakan oleh tesedia dengan memeriksa Network pada Browser. Jika sukses tampilannya akan menjadi seperti ini:

![image](https://user-images.githubusercontent.com/62321356/80011916-badba700-84f6-11ea-905e-8dec423bbcac.png)

- Setelah itu update file **app.component.html** sehingga seperti pada kode berikut:

![image](https://user-images.githubusercontent.com/62321356/80012061-f1192680-84f6-11ea-852c-0dc0563983c8.png)

- Jika semua sudah benar maka tampilannya akan seperti berikut, tampilan ini mengambil data dari database yang tadi sudah 
 kita buat dilangkah sebelumnya.

![y](https://user-images.githubusercontent.com/62321356/80012568-b4016400-84f7-11ea-863e-58068f44e5a0.png)


- **Menambahkan Data Baru**, sekarang kita akan membuat dialog tambah data baru untuk menyimpan data ke database.
   Caranya sebagai berikut :
 
- Buka kembali file **api.service.ts** lalu ubah menjadi seperti gambar berikut . fungsi simpan(data) akan mengirimkan data ke server dengan metode POST.

![image](https://user-images.githubusercontent.com/62321356/80012786-0c386600-84f8-11ea-9dc3-db56cd3f748b.png)

- Buka file ** tambah-alamat.component.ts** . Parameter data pada fungsi simpan() diperoleh dari tombol yang terdapat pada **tambah-alamat.component.html**. Parameter data tersebut merupakan objek yang berisi data-data formulir. 
 Ubahlah kodingannya hingga menjadi seperti gambar berikut.

![image](https://user-images.githubusercontent.com/62321356/80012969-56b9e280-84f8-11ea-8ae1-bcabb081833f.png)

- Selanjutnya buka file **tambah-alamat.component.html** dan sesuaikan sehigga kode menjadi seperti berikut ini:

![image](https://user-images.githubusercontent.com/62321356/80013206-bd3f0080-84f8-11ea-8e1e-ca388395bf58.png)

- Tambahkan modul Form pada **app.module.ts**. Buka file tersebut dan sesuaikan kode dengan tambahan berikut: 

![image](https://user-images.githubusercontent.com/62321356/80013360-f0818f80-84f8-11ea-81d1-8852e1759866.png)


- **Membuat List Daftar Alamat Otomatis Diperbarui** ,
Selanjutnya membuat daftar alamat otomatis diperbarui caranya dengan buka file **app.component.ts** lalu tambahkan kodingan berikut. 

![image](https://user-images.githubusercontent.com/62321356/80013476-258de200-84f9-11ea-913b-60515abf2dc2.png)

- **Menampilkan Data** ,
Selanjutnya menampilkan data dengan sesuaiakan button yang membuka dialog detail data pada file **app.component.html** .

![image](https://user-images.githubusercontent.com/62321356/80013600-58d07100-84f9-11ea-968c-d84693cdf261.png)

- Selanjutnya buka file **app.component.ts** dan beri kodingan berikut.

![image](https://user-images.githubusercontent.com/62321356/80013709-874e4c00-84f9-11ea-9e12-0fc1fbf7af7d.png)

- Buka file **detail-alamat.component.ts** dan beri kodingan seperti berikut ini.

![image](https://user-images.githubusercontent.com/62321356/80013854-bbc20800-84f9-11ea-821a-ecad6950f618.png)

- Selanjutnya buka file **detail-alamat.component.html** dan ubah kodingannya menjadi seperti berikut ini:

![image](https://user-images.githubusercontent.com/62321356/80014094-05aaee00-84fa-11ea-9b80-e3ef0439238c.png)

- **Memperbarui Data** ,buka file **app.component.html** dan pastikan tombol **Edit Data** sudah memuat perintah untuk membuka dialog, dilengkapi dengan parameter item (editAlamat(item)).

![image](https://user-images.githubusercontent.com/62321356/80014304-4d317a00-84fa-11ea-92b8-7e50ba3feaf4.png)

- Habis itu ubah kode pada **app.component.ts** sehingga fungsi untuk menampilkan dialog formulir seperti gambar berikut:

![image](https://user-images.githubusercontent.com/62321356/80014456-85d15380-84fa-11ea-97f7-ffa1b1c03ad3.png)

- Setelah itu coba ubah file **tambah-alamat.component.ts** seperti gambar berikut:

![image](https://user-images.githubusercontent.com/62321356/80014683-d5b01a80-84fa-11ea-9b60-39a6a3e234b6.png)

- Ubah file **app.component.ts** untuk fungsi buatAlamat() agar fungsi simpan(data) memiliki dua fungsi yakni menambahkan data baru atau memperbarui data yang sudah ada. Lakukan seperti gambar berikut:

![image](https://user-images.githubusercontent.com/62321356/80014819-0c863080-84fb-11ea-95b4-a9822afc402c.png)

- **Menghapus Data** , Membuat fungsi hapus data caranya 
  Untuk membuat fungsi penghapusan data, kita perlu untuk menambahkan kodiingan pada app.component.ts. Pastikan perintah 
  hapus pada tombol sudah dilengkapi dengan paramter id data

![image](https://user-images.githubusercontent.com/62321356/80014993-4f480880-84fb-11ea-9da5-13e06d7de81e.png)


- **Terahir Mendistribusikan Aplikasi ke Website** 
Tahap terakhir adalah mendistribusikan aplikasi Angular agar dapat dijalankan pada browser. 
Caranya dengan menuniskan perintah berikut ini:

![image](https://user-images.githubusercontent.com/62321356/80015157-89190f00-84fb-11ea-9333-2ecff390ddfb.png)

- **Perintah tersebut akan menciptakan folder dist pada proyek Angular**.
Setelah itu maka akan jadi folder yang berisikan file file berikut ini, lalu pindah ke dalam file htdoc supaya biar di panggil dengan cara menuliskan perintah localhost/buku-alamatnya.

![Untitled](https://user-images.githubusercontent.com/62321356/80015444-f0cf5a00-84fb-11ea-8496-5db8a24c1e77.png)


SEKIAN DARI SAYA KURANG LEBIHNYA MOHON MAAF.....
**WASSALAMMUALAIKUM WR WB.....**









 

 

























