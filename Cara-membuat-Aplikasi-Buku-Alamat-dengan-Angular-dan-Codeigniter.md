**Bismillahirrahmanirrahim, berikut adalah cara membuat Aplikasi Buku Alamat dengan Angular dan Codeigniter.**
***

**Yang dibutuhkan saat membuat Aplikasi ini adalah:**
* Instal Angular
* Memasang Template
* Instal Codeigniter
* Membuat Data Server
***

**Langkah-langkahnya sebagai berikut:**

***


**1.	Memulai Angular**
-	Buka command prompt lalu buat folder Buku-Alamat  dengan memasukkan perintah “ng new Buku-Alamat” 
-	Akan keluar pertanyaan  “Would you like to add Angular routing? (y/N)”. Ketik y
-	Selanjutnya akan muncul pertanyaan Which stylesheet format would you like to use?. Pilihlah CSS (tunggu beberapa saat untuk proses penginstalan)
![1](https://user-images.githubusercontent.com/62319228/79117791-45652d80-7db6-11ea-8674-3cb4ae1da69e.png)
-	Masuk kedalam folder buku alamat dengan memasukkan perintah “cd Buku-Alamat”
-	Masukkan perintah “ng serve” agar dapat kita akses dengan mengetik localhost:4200 di browser. 
![2](https://user-images.githubusercontent.com/62319228/79117818-54e47680-7db6-11ea-96db-13e17568f0f2.png)

***

**2.	Memasang Template**
-	Masukkan perintah “ ng add @angular/material”
Pastikan terminal sudah masuk ke folder project Angular yang sebelumnya sudah dibuat. Jika server sebelumnya masih berjalan, tekan Ctrl+C untuk menghentikan server Angular yang berjalan.
-	Setelah itu pilih tema yang kita inginkan.

***

**3.	Menerapkan Template dalam Aplikasi**
-	Buka file app.module.ts dan import modul maerial desain seperti pada kode program berikut
![41](https://user-images.githubusercontent.com/62319228/79249357-5b9ee680-7ea7-11ea-8094-b1a0058f4d62.png)
-	Masukkan komponen desain pada app.component.html.Hapus semua yang ada pada file tersebut dan ganti dengan komponen toolbar dibawah ini:

       ![42](https://user-images.githubusercontent.com/62319228/79249358-5c377d00-7ea7-11ea-80a6-2d0d14d34897.png)
-	Desain User Interface (UI) yang akan kita buat adalah seperti pada gambar berikut:
![3](https://user-images.githubusercontent.com/62319228/79117866-7b0a1680-7db6-11ea-8507-f82fec9dec27.png)

***

**4.	Membuat toolbar**
-	Tambahkan CSS pada file app.component.css dengan kode berikut ini
![43](https://user-images.githubusercontent.com/62319228/79249359-5cd01380-7ea7-11ea-9739-606ba85d058b.png)
-	Tambahkan modul komponen Button pada app.module.ts

       ![44](https://user-images.githubusercontent.com/62319228/79249361-5cd01380-7ea7-11ea-9f25-25ed4731dbde.png)
-	Tambahkan button pada app.component.html didalam Toolbar
![45](https://user-images.githubusercontent.com/62319228/79249576-acaeda80-7ea7-11ea-9afa-b0fab1cf0500.png)

***
**5.	Membuat card daftar alamat**
- Memasukkan komponen Card, List, dan Icon kedalam app.module.ts
![46](https://user-images.githubusercontent.com/62319228/79249581-ade00780-7ea7-11ea-90d8-87dbd5c6f809.png)
-	Membuat desain card pada app.component.html. kita akan memasukkan gambar, gambar disimpan pada folder assets dengan nama avatar

       ![47](https://user-images.githubusercontent.com/62319228/79249583-ade00780-7ea7-11ea-9da9-cd55f0e0c648.png)
-	Menambahkan CSS pada app.component.css
![48](https://user-images.githubusercontent.com/62319228/79249585-ae789e00-7ea7-11ea-81d5-a74728711ab1.png)

***
**6.	Membuat list menu**

   ![4](https://user-images.githubusercontent.com/62319228/79117925-9ffe8980-7db6-11ea-9c12-10d1ef7495c8.png)
-	Tambahkan kode pada bagian berikut ini:

Pada app.module.ts

  ![49](https://user-images.githubusercontent.com/62319228/79249587-af113480-7ea7-11ea-83ae-7521f9e52380.png)

Pada app.component.html

  ![50](https://user-images.githubusercontent.com/62319228/79249588-afa9cb00-7ea7-11ea-99d3-e451639954b4.png)

***
**7.	Dialog penambah alamat**
![5](https://user-images.githubusercontent.com/62319228/79117951-b60c4a00-7db6-11ea-865c-664a66387706.png)
-	Tambahkan modul MatDialog, MatFormField, dan MatInput pada app.module.ts
![51](https://user-images.githubusercontent.com/62319228/79252561-07e2cc00-7eac-11ea-8cb1-ade0ee9e9d64.png)
-	Membuat Component baru untuk membuat desain dialog. Melalui terminal,tuliskan perintah berikut.
![52](https://user-images.githubusercontent.com/62319228/79252563-087b6280-7eac-11ea-8ae0-e94d77eef540.png)
-	Perintah tadi akan membuat beberapa file secara otomatis seperti tampak pada gambar berikut:
![53](https://user-images.githubusercontent.com/62319228/79252556-06b19f00-7eac-11ea-9ea1-dc9d0ed7830c.png)
-	Tambahkan “TambahAlamatComponent” pada atribut EntryComponents yang ada pada app.module.ts.
![54](https://user-images.githubusercontent.com/62319228/79252662-319bf300-7eac-11ea-800e-8a7dcb7e5779.png)
- Pada file tambah-alamat/tambah-alamat.component.html buatlah kode HTML berikut:
![6](https://user-images.githubusercontent.com/62319228/79117990-cde3ce00-7db6-11ea-8514-daa34f9ad05a.png)
-	Menambahkan perintah untuk menampilkan dialog dengan cara menambahkan kode pada file app.component.ts.
![55](https://user-images.githubusercontent.com/62319228/79252663-32348980-7eac-11ea-9202-88091b54fd6f.png)
-	Tambahkan perintah (click)="tambahAlamat()" pada file app.component.html.
![56](https://user-images.githubusercontent.com/62319228/79252666-32cd2000-7eac-11ea-8e73-dd5bda62cac3.png)

***
**8.	Dialog detail alamat**
![7](https://user-images.githubusercontent.com/62319228/79118024-e358f800-7db6-11ea-9561-ddf8adc47376.png)
-	Buatlah komponen baru dengan menuliskan “ng generate component detail-alamat pada terminal.
![57](https://user-images.githubusercontent.com/62319228/79252661-306ac600-7eac-11ea-9b32-4db0cc8f5242.png)
-	Tambahkan kode HTML berikut ini pada detail-alamat.component.html
![8](https://user-images.githubusercontent.com/62319228/79118056-f53a9b00-7db6-11ea-98ad-1a9b626c5116.png)
-	Kemudian panggil fungsi detailAlamat() melalui tombol DETAIL pada list menu.
![58](https://user-images.githubusercontent.com/62319228/79253230-0b2a8780-7ead-11ea-8e8f-4ec1c306408f.png)

***
**9.	Membuat dialog konfirmasi hapus data**
![9](https://user-images.githubusercontent.com/62319228/79118108-19967780-7db7-11ea-9dfc-25680da76ab7.png)
-	Buatlah komponen baru dengan menuliskan “ng g c dialog-konfirmasi pada terminal.
![59](https://user-images.githubusercontent.com/62319228/79253216-07970080-7ead-11ea-9ab2-af1e4a426368.png)
-	Menambahkan DialogKonfirmasiComponent pada atribut entryComponents pada file app.module.ts.Import komponen DialogKonfirmasiComponent pada app.component.ts dan tambahkan fungsi untuk menampilkan dialog.
![60](https://user-images.githubusercontent.com/62319228/79253392-53e24080-7ead-11ea-996d-46775fbe5206.png)
-	 tambahkan kode HTML pada file dialog-konfirmasi/dialog-konfirmasi.html.
![10](https://user-images.githubusercontent.com/62319228/79118138-32069200-7db7-11ea-813b-ba12cd7c8cfe.png)
-	menambahkan fungsi konfirmasi() pada dialog-konfirmasi/dialog-konfirmasi.ts
![62](https://user-images.githubusercontent.com/62319228/79253904-1fbb4f80-7eae-11ea-8f44-d680ca8e4a18.png)

***
**10.	Membuat Dialog Edit Data**

menu EDIT pada list alamat akan kita kerjakan pada tahap selanjutnya.

***

**11.	Membuat API menggunakan codeigniter**
- Unduh file dari repositori github https://github.com/faridsurya/restapi_codeigniter3. Ekstraksi file aplikasi dan pindahkan pada folder htdocs pada XAMPP. Ubah nama folder menjadi rest-api.
![11](https://user-images.githubusercontent.com/62319228/79118179-4ea2ca00-7db7-11ea-9bfa-185a599a4f41.png)
-	Pastikan isi folder rest-api adalah seperti berikut ini:
![12](https://user-images.githubusercontent.com/62319228/79118205-67ab7b00-7db7-11ea-816b-dc1ef7207330.png)

***

**12.	Mengatur koneksi HTTP angular**
-	memasang modul HTTP pada app.module.ts. terlihat penambahan pada baris 18 dan 36
![63](https://user-images.githubusercontent.com/62319228/79253895-1e8a2280-7eae-11ea-893f-abbc02439d06.png)
-	Jalankan perintah ng g service api

     ![last](https://user-images.githubusercontent.com/62319228/79254976-bf2d1200-7eaf-11ea-84ac-fe9a1ba04ec8.png)
-	Tuliskan kode berikut ini pada file api.service.ts.
![65](https://user-images.githubusercontent.com/62319228/79254584-27c7bf00-7eaf-11ea-85d8-4906c3affb0a.png)

-	Setelah itu, memanggil data pada server melalui komponen app.component.ts. Tambahkan kode berikut ini pada file app.component.ts.
![66](https://user-images.githubusercontent.com/62319228/79254585-28f8ec00-7eaf-11ea-8cfb-01e4acd7d58f.png)
![67](https://user-images.githubusercontent.com/62319228/79254587-29918280-7eaf-11ea-8bb2-b7a34a955632.png)
-	Jalankan app angular (jangan lupa hidupkan xampp). Periksa localhost dan klik “
ctrl+shift+I” untuk menampilkan bagian sebelahnya. Focus pada network dan klik status 
![13](https://user-images.githubusercontent.com/62319228/79118247-90337500-7db7-11ea-88fe-fe8ddf837f6d.png)

***

**13.	Membuat database di app phpmyadmin**

![14](https://user-images.githubusercontent.com/62319228/79118329-d4bf1080-7db7-11ea-9247-e08b82299a02.png)
-masukan perintah pada sql:
INSERT INTO `alamat` (`id`, `nama`, `hp`, `email`, `alamat`, `kota`, `propinsi`,`kodepos`) VALUES (NULL, 'Hasanuddin', '0868393826', 'hasanudin@gmail.com', 'Jl. Kenangan No. 66 Umbulharjo', 'Yogyakarta', 'DIY','23456');

-	Jika sudah selesai maka tampilannya akan seperti ini
![15](https://user-images.githubusercontent.com/62319228/79118332-d8529780-7db7-11ea-8d53-e1ea58734dcb.png)
-	Buka file pada application/config/database.php dan isikan buku_alamat pada atribut database sesuai dengan nama database yang sudah kita buat pada langkah pertama.
![16](https://user-images.githubusercontent.com/62319228/79118335-db4d8800-7db7-11ea-9c62-34600984c30c.png)
-	buka file application/controllers/Api.php yang ada pada aplikasi API Codeigniter. Tuliskan kode berikut
![17](https://user-images.githubusercontent.com/62319228/79118345-df79a580-7db7-11ea-81eb-6e79df3d61a9.png)

***

**14.	Menampilkan data pada aplikasi angular**
-	update file api.service.ts sehingga menjadi seperti kode berikut:
![18](https://user-images.githubusercontent.com/62319228/79118348-e2749600-7db7-11ea-90d2-8420e8a96b12.png)
-	Update file app.component.ts.
![68](https://user-images.githubusercontent.com/62319228/79254590-29918280-7eaf-11ea-9db2-ccf3da8c4677.png)
-	Jalankan aplikasi Angular dan periksa apakah data alamat yang disediakan oleh API Codeigniter sudah tesedia dengan memeriksa Network pada Browser.
![19](https://user-images.githubusercontent.com/62319228/79118581-88280500-7db8-11ea-8905-b14376376522.png)
-	 update file app.component.html sehingga seperti pada kode berikut:
![20](https://user-images.githubusercontent.com/62319228/79118584-89593200-7db8-11ea-8d1d-436876611804.png)

***

**15.	Menambahkan data baru**
-	buka kembali file api.service.ts lalu ubah menjadi seperti gambar berikut . fungsi simpan(data) akan mengirimkan data ke server dengan metode POST
![21](https://user-images.githubusercontent.com/62319228/79118586-8a8a5f00-7db8-11ea-96ef-7aeb94935c6a.png)
-	setelah itu buka file tambah-alamat.component.ts. Parameter data pada fungsi simpan() diperoleh dari tombol yang terdapat pada tambah-alamat.component.html. Parameter data tersebut merupakan objek yang berisi data-data formulir. Ubahlah kodingannya hingga menjadi seperti gambar berikut
![22](https://user-images.githubusercontent.com/62319228/79118588-8bbb8c00-7db8-11ea-862e-cbc2d4d71692.png)
-	selanjutnya buka file tambah-alamat.component.html dan sesuaikan sehigga kode menjadi seperti berikut ini:
![23](https://user-images.githubusercontent.com/62319228/79118592-8d854f80-7db8-11ea-851b-6b762db72508.png)
-	tambahkan modul Form pada app.module.ts. Buka file tersebut dan sesuaikan kode dengan tambahan berikut:
Tambahan pada baris 19 dan 44
![24](https://user-images.githubusercontent.com/62319228/79118594-8eb67c80-7db8-11ea-9928-d963357b1fa7.png)

***

**16.	Membuat list daftar alamat otomatis diperbaharui**
-	buka file app.component.ts lalu tambahkan kodingan berikut
![25](https://user-images.githubusercontent.com/62319228/79118574-83fbe780-7db8-11ea-92bd-90cf2d4a741b.png)

***

**17.	Menampilkan data**
-	sesuaiakan trigger pada tombol yang membuka dialog detail data pada file app.component.html.
![26](https://user-images.githubusercontent.com/62319228/79118758-ef45b980-7db8-11ea-8ec4-c8f3e49ed2db.png)
-	buka file app.component.ts dan sesuaikan kode dengan kode berikut:
![27](https://user-images.githubusercontent.com/62319228/79118759-efde5000-7db8-11ea-8255-2c314c093b09.png)
-	buka file detail-alamat.component.ts dan sesuaikan kode menjadi seperti berikut:
Tambahan pada baris 2 dan 11
![28](https://user-images.githubusercontent.com/62319228/79118760-f10f7d00-7db8-11ea-91f7-fa6c29728b51.png)
-	buka file detail-alamat.component.html dan sesuaikan kode menjadi seperti berikut ini:
Tambahan tanda {{}}
![29](https://user-images.githubusercontent.com/62319228/79118756-ed7bf600-7db8-11ea-860f-2a8755aaba59.png)

***

**18.	Memperbaharui data**
-	buka file app.component.html dan pastikan tombol Edit Data sudah memuat perintah untuk membuka dialog, dilengkapi dengan parameter item (editAlamat(item)).
![69](https://user-images.githubusercontent.com/62319228/79254595-2ac2af80-7eaf-11ea-8d72-e773497efce4.png)
-	 sesuaikan kode pada app.component.ts sehingga fungsi untuk menampilkan dialog formulir menjadi seperti berikut:
![30](https://user-images.githubusercontent.com/62319228/79176631-f3aaba80-7e2a-11ea-8d5c-ef78c3cb1f50.png)

***
	
**19.	Menghapus data**
-	Untuk menambahka fungsi penghapusan data, kita perlu untuk melakukan modifikasi pada app.component.ts. Sesuaikan kode sehigga menjadi seperti berikut:
![31](https://user-images.githubusercontent.com/62319228/79176625-f0afca00-7e2a-11ea-81e0-84a13a810c69.png)
-	Pastikan perintah hapus pada tombol sudah dilengkapi dengan paramter id data.
![70](https://user-images.githubusercontent.com/62319228/79254600-2b5b4600-7eaf-11ea-8ed3-2fc881ffea36.png)

***

**20.	Mendistribusikan Aplikasi ke Website**
-	Tahap terakhir adalah mendistribusikan aplikasi Angular agar dapat dijalankan pada browser. Jalankan perintah berikut ini:
![32](https://user-images.githubusercontent.com/62319228/79176802-6b78e500-7e2b-11ea-9c9a-281649631f18.png)
Tunggu beberapa saat untuk proses instal. Jika sudah hasilnya seperti ini
![33](https://user-images.githubusercontent.com/62319228/79176804-6c117b80-7e2b-11ea-8f37-fc529870ce59.png)
Perintah tersebut akan menciptakan folder dist pada proyek Angular.
![34](https://user-images.githubusercontent.com/62319228/79176798-69af2180-7e2b-11ea-9367-6279bbc315c7.png)
-	Pindahkan isi folder tersebut pada folder htdocs pada Xampp. Pastikan nama folder pada htdocs adalah buku-alamat. 
![35](https://user-images.githubusercontent.com/62319228/79176866-93684880-7e2b-11ea-81d8-c092474a7601.png)
-	Akses melalui browser dengan alamat localhost/buku-alamat. Itulah aplikasi Angular pertama Anda yang berhasil didistribusikan dalam web
![36](https://user-images.githubusercontent.com/62319228/79176863-919e8500-7e2b-11ea-9336-3a7872b5832d.png)

***

# Dibawah ini adalah beberapa eror yang saya dapat saat :
**-	Typo dalam mengetik**
![38](https://user-images.githubusercontent.com/62319228/79176931-bc88d900-7e2b-11ea-8407-aa1ad28cbf2c.png)
Dalam membuat program ini harus memiliki ketelitian. Bahkan salah satu huruf saja bisa menyebabkan eror dan akibatnya program tidak jalan
![WhatsApp Image 2020-04-13 at 11 48 48](https://user-images.githubusercontent.com/62319228/79255862-31eabd00-7eb1-11ea-8b18-4623f615e89f.jpeg)
Tampilan diatas adalah cara agar saya tau eror program saya dibagian mana. Saya menggunakan command prompt – masuk ke folder project dan ketik “ng serve”. Jika sudah tidak ada eror dalam program maka tampilan akan muncul seperti ini : 
![benar](https://user-images.githubusercontent.com/62319228/79256530-601ccc80-7eb2-11ea-8801-9c8eda5f266c.jpeg)

**-	Membuat database**

Penyebab eror karena saya masih kurang paham dengan petunjuk yang diberikan hingga mengharuskan saya bertanya kepada yang sudah paham
![WhatsApp Image 2020-04-09 at 19 49 05](https://user-images.githubusercontent.com/62319228/79255732-010a8800-7eb1-11ea-83f4-ddbda37276fb.jpeg)
![WhatsApp Image 2020-04-09 at 19 51 29](https://user-images.githubusercontent.com/62319228/79255751-07006900-7eb1-11ea-8a6b-f0aa4549f72a.jpeg)
![WhatsApp Image 2020-04-09 at 20 05 42](https://user-images.githubusercontent.com/62319228/79255778-0f58a400-7eb1-11ea-839d-0e5b388797de.jpeg)
Dalam mengatasi eror disini saya menggunakan teamviewer dengan teman, sehingga dia bisa memperbaiki cara saya yang salah dalam membuat database. Dengan menggunakan teamviewer disini teman bisa langsung mengontrol projek kita melalui komputernya, jadi sangat cocok jika sedang mengerjakan tugas walau berjauhan.


***

**Alhamdulillah, mungkin itu adalah langkah-langkah membuat Aplikasi Buku Alamat dengan Angular dan Codeigniter. Mohon maaf apabila masih banyak kekurangan.**
# Selamat Mencoba..