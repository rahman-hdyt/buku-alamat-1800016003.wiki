## Sedikit penjelasan tentang angular dan codeigniter
Angular adalah AngularJS adalah open source web application framework. Ini awalnya dikembangkan tahun 2009 oleh Misko Hevery dan Adam Abrons. dan sekarang dikelola oleh Google. Sedangkan codeigniter adalah  aplikasi sumber terbuka yang berupa kerangka kerja PHP dengan model MVC untuk membangun situs web dinamis dengan menggunakan PHP. CodeIgniter memudahkan pengembang web untuk membuat aplikasi web dengan cepat dan mudah dibandingkan dengan membuatnya dari awal.

## Langkah-Langkah Membuat Aplikasi Buku Alamat
**Melakukan Instalasi Angular di PC** 
Untuk langkah instalasi sudah dijelaskan di praktikum sebelumnya pada repositori tekweb_1800016003.

**Membuat Project Baru Melalui Command Prompt**

Buka command prompt lalu masuk ke direktori yang diinginkan tempat meletakkan project, lalu masukkan perintah : ng new buku-alamat
![2](https://user-images.githubusercontent.com/62318109/79125055-b19c5d00-7dc7-11ea-9801-ddfa7a6ed623.JPG)
Perintah ng new buku-alamat akan menghasilkan folder baru bernama buku-alamat.
setelah folder buku-alamat berhasil dibuat, masukkan ke folder buku-alamat lalu masukkan perintah: ng serve
![2 2](https://user-images.githubusercontent.com/62318109/79134569-211a4880-7dd8-11ea-921f-60c7c94fb7cf.JPG)
Buka browser lalu akses localhost:4200 untuk melihat halaman awal aplikasi web yang telah dibuat
![2 2](https://user-images.githubusercontent.com/62318109/79134747-63dc2080-7dd8-11ea-9d9a-07731a27f457.JPG)
Struktur file aplikasi angular yang terbentuk adalah sebagai berikut:
![image](https://user-images.githubusercontent.com/62318109/79222068-19fb4500-7e81-11ea-9c9d-e61ac67c6abe.png)
    
    * app-routing-module.ts untuk mengatur navigasi.
    * app.component.css untuk membuat style desain user interface
    * app.component.html untuk membuat desain user interface.
    * app.component.spec.ts
    * app.component.ts untuk menuliskan perintah-perintah program termasuk algoritma.
    * app.module.ts file utama aplikasi untuk mengatur library-libary yang digunakan termasuk mengatur routing dan 
      component yang digunakan.

**Memasang framework untuk desain UI**

Ada beberapa framework yang bisa digunakan, namun pada kesempatan kali ini kita menggunakan framework Material Desain (MD). Untuk memasang framework Material Desain dapat dilakukan dengan membuka CMD, buka folder lokal tempat project, lalu masukkan perintah :  ng add @angular/material.
![3 1](https://user-images.githubusercontent.com/62318109/79222731-46fc2780-7e82-11ea-9eb9-c09295d7fa93.JPG)
pada saat proses installasi, MD akan memberikan pilihan tema source code. Pilih salah satu lalu tekan enter
![3 1](https://user-images.githubusercontent.com/62318109/79222916-9c383900-7e82-11ea-8340-bb3c231c2c11.JPG)
Selain itu MD juga menyediakan pilihan untuk memasukkan library untuk animasi.

**Menerapkan Template Pada Aplikasi**
1. Memasukkan modul komponen Material Desain kedalam modul app.module.ts
buka folder buku-alamat dengan menggunakan text editor, disini saya menggunakan visual studio code. Buka modul app.module.ts.Buka file app.module.ts dan import modul maerial desain seperti pada kode program berikut:
![2 2](https://user-images.githubusercontent.com/62318109/79233413-06f17080-7e93-11ea-88c7-55b4ed58253a.JPG)

komentar "// tambahan baru" adalah linescript yang sebelumnya tidak ada namun ditambahkan kedalam modul.
2. Memasukkan komponen desain pada app.component.html
buka file app.component.html, hapus semua code lalu tambahkan code seperti berikut :
![2 2](https://user-images.githubusercontent.com/62318109/79234873-15408c00-7e95-11ea-87db-1c51742183ea.JPG)

jika sudah refresh tampilan aplikasi di browser, jika tidak bisa lakukan ng serve ulang pada cmd.Maka tampilannya akan seperti berikut :
![2 2](https://user-images.githubusercontent.com/62318109/79235593-01e1f080-7e96-11ea-90f5-0e5b43189f14.JPG)

**Membuat Desain UI**

Desain UI yang akan kita buat pada aplikasi buku alamat ini adalah seperti berikut :
![2 2](https://user-images.githubusercontent.com/62318109/79236120-bc71f300-7e96-11ea-8b15-202da10495fb.JPG)
Menu-menu yang terdapat pada aplikasi yaitu :

    1. Pengguna menekan tombol Tambah Alamat untuk membuat alamat baru kemudian sistem membuka dialog yang berisi formulir 
       data alamat.

    2. Setiap daftar alamat berisi 3 menu yaitu DETAIL, EDIT, dan DELETE. Menu detail akan membuka dialog detail alamat. 
       Menu Edit akan membuka dialog edit data. Menu delete akan membuka dialog konfirmasi penghapusan data.
**Membuat Toolbar**

Pada tahap ini kita akan menambahkan tombol tambah alamat pada aplikasi di pojok kanan atas, caranya sebagai berikut.
1. Tambahkan code CSS pada file app.component.css yang sebelumnya kosong dengan code seperti berikut :
 ![2 2](https://user-images.githubusercontent.com/62318109/79239879-4459fc00-7e9b-11ea-946e-47f47bd6eb6e.JPG)
2. Tambahkan button pada aplikasi dengan menambahkan code berikut pada app.module.ts : 
![2 2](https://user-images.githubusercontent.com/62318109/79240430-f85b8700-7e9b-11ea-8baf-0e20bd8f3e3c.JPG)
3. Tambahkan code button pada app.component.html didalam Toolbar :
![2 2](https://user-images.githubusercontent.com/62318109/79240591-2e990680-7e9c-11ea-9b98-604ae9ddc3a2.JPG)

Sehingga tampilannya seperti berikut:
![2 2](https://user-images.githubusercontent.com/62318109/79240889-88013580-7e9c-11ea-9248-3209ab30cd1c.JPG)
**Membuat Card Daftar Alamat**

Card alamat adalah sub-menu pada list untuk menampilkan data alamat. Komponen yang dugunakan adalah Card, List, Icon, dan Button. Caranya sebagai berikut :
1. Memasukkan komponen Card, List, dan Icon kedalam app.module.ts
![2 2](https://user-images.githubusercontent.com/62318109/79437586-95353600-7ffc-11ea-9d2c-3a045e6e102d.JPG)
2. Membuat Desain Card 
Buka file app.component.html tambahkan code berikut:
![2 2](https://user-images.githubusercontent.com/62318109/79460337-e0f8d700-801e-11ea-91ea-431c72b1fcd2.JPG)

Sehingga Hasilnya sepeti berikut:
![2 2](https://user-images.githubusercontent.com/62318109/79460441-0ab1fe00-801f-11ea-95a3-07e4c90bb0e0.JPG)

Untuk gambar avatar sendiri bisa didownload lalu letakkan pada "..src/assets" dengan ekstensi .png
3.Terkahir tambahkan css pada app.component.css. CSS ".container" akan membuat tampilan card memiliki batas 100px di kanan dan kiri serta batas 50px di atas dan bawah.

![2 2](https://user-images.githubusercontent.com/62318109/79461331-3a153a80-8020-11ea-92ed-b08da9ead5cc.JPG)

Sehingga tampilannya seperti berikut :
![2 2](https://user-images.githubusercontent.com/62318109/79461508-747ed780-8020-11ea-889c-ac6fe89aa92f.JPG)

**Membuat List Menu**

List menu merupakan  komponen Material Desain untuk menampilkan daftar menu. Untuk daftar menu yang akan ditampilkan pada aplikasi buku alamat ini adalah DETAIL, DELETE, EDIT. caranya sebagai berikut : 
1. Pada app.module.ts tambahkan code berikut : 

![2 2](https://user-images.githubusercontent.com/62318109/79462332-890f9f80-8021-11ea-8378-251fd9c94685.JPG)

2. Pada app.component.htmltambahkan code berikut : 
![2 2](https://user-images.githubusercontent.com/62318109/79463799-7e560a00-8023-11ea-8414-2adbcb34e4ea.JPG)

Maka tampilannya sebagai berikut : 
![2 2](https://user-images.githubusercontent.com/62318109/79464100-dd1b8380-8023-11ea-8686-452f41390654.JPG)

**Dialog Penambahan Alamat**

Aplikasi ini menggunakan MatDialog untuk menambahkan data baru.  Caranya sebagai berikut : 
1. Tambahkan code berikut pada app.module.ts : 

![2 2](https://user-images.githubusercontent.com/62318109/79465943-279dff80-8026-11ea-85b0-93bf3b8d2020.JPG)

_Problem: jangan lupa untuk selalu menambahkan variabel Mat pada imports sesuai import yang dimasukkan jika tidak akan terjadi error seperti dibawah_ : 

![2 2](https://user-images.githubusercontent.com/62318109/79465567-b3fbf280-8025-11ea-8378-2e9950b37cee.JPG)
2. Kemudian buatlah Component baru untuk membuat desain dialog. Buka cmd baru, masuk ke folder buku-alamat, lalu tuliskan code berikut : 
![2 2](https://user-images.githubusercontent.com/62318109/79467618-28379580-8028-11ea-8bfa-492003c35e53.JPG)

Maka akan terbentuk 4 file baru, secara otomatis sistem Angular juga menambahkan kode baru pada app.module.ts. Kode baru tersebut adalah declarations :

![2 2](https://user-images.githubusercontent.com/62318109/79467871-78165c80-8028-11ea-863f-fa43cb9d8333.JPG)

Karena komponen baru tersebut akan ditampilkan sebagai Dialog maka kita perlu menambahkan komponen tersebut pada atribut EntryComponents yang ada pada app.module.ts. : 

![2 2](https://user-images.githubusercontent.com/62318109/79469033-df80dc00-8029-11ea-86b7-7cbbecef5936.JPG)

_Problem : jangan lupa untuk menambahkan tanda koma sebagai pemisah antara atribut, jika tidak maka akan error_
![2 2](https://user-images.githubusercontent.com/62318109/79468849-a5afd580-8029-11ea-93c5-0ba35546f299.JPG)

3. Membuat desain HTML tambahkan alamat baru. Pada file tambah-alamat/tambah-alamat.component.html masukkan code berikut:
![2 2](https://user-images.githubusercontent.com/62318109/79469342-3edeec00-802a-11ea-88de-31df1c4e8daf.JPG)

Tambahkan perintah untuk menampilkan dialog. Caranya tambahkan kode berikut pada file app.component.ts. : 
![2 2](https://user-images.githubusercontent.com/62318109/79469951-025fc000-802b-11ea-9a62-2396c54cfbe1.JPG)

Perintah tersebut memanggil halaman TambahAlamatComponent untuk ditampilkan dalam dialog.

Menambahkan trigger pada tombol TAMBAH ALAMAT yang ada pada Toolbar. Tombol tersebut digunakan untuk memanggil fungsi buatAlamat(). Tambahkan perintah (click)="tambahAlamat()" pada file app.component.html.

![2 2](https://user-images.githubusercontent.com/62318109/79470255-64b8c080-802b-11ea-93af-a21abce598b4.JPG)

Maka hasilnya sebagai berikut : 
![2 2](https://user-images.githubusercontent.com/62318109/79470384-84e87f80-802b-11ea-86e0-771f5f7aadca.JPG)

**Dialog Detail Alamat**

Selanjutnya adalah membuat dialog detail alamat yang berisikan informasi yang lebih detail dari setiap alamat yang ditambahkan. Untuk langkah-langkahnya sebagai berikut :
1. Membuat komponen baru yaitu detail-alamat. Buka cmd, masuk ke folder project, lalu jalankan perintah "_ ng generate component detail-alamat_".
![2 2](https://user-images.githubusercontent.com/62318109/79638975-d5d6b000-81b2-11ea-8184-c628e11fec5f.JPG)

2. Buka file detail-alamat.component.html, hapus semua code lalu tambahkan code berikut : 

![2 2](https://user-images.githubusercontent.com/62318109/79639052-47aef980-81b3-11ea-9d8d-668080458673.JPG)

3. Tambahkan komponent DetailAlamatComponent pada app.component.ts dan juga fungsi untu membuka dialog : 
![2 2](https://user-images.githubusercontent.com/62318109/79639156-00753880-81b4-11ea-94b9-f0c556ffdd13.JPG)

4. Tambahkan DetailAlamatComponent pada EntryComponent pada app.module.ts : 
![2 2](https://user-images.githubusercontent.com/62318109/79639227-93ae6e00-81b4-11ea-88e6-840544309abe.JPG)

5. Terakhir buka app.component.html, dan tambahkan code (click)="detailAlamat()" untuk memanggil fungsi detail alamat : 
![2 2](https://user-images.githubusercontent.com/62318109/79639273-06b7e480-81b5-11ea-8267-545a49504c80.JPG)

6. Tampila dialog detail alamat : 
![2 2](https://user-images.githubusercontent.com/62318109/79639389-c4db6e00-81b5-11ea-8084-9fb37076eb18.JPG)


**Membuat Dialog Konfirmasi Hapus Data**

Konfirmasi hapus data perlu dibuat dengan tujuan menanyakan dan memastikan pengguna bahwa akan menghapus data yang tepat. Untuk langkah-langkahnya sebagai berikut : 
1. Membuat komponen baru yaitu dialog-konfirmasi. Buka cmd, masuk ke folder project, lalu jalankan perintah "_ ng g c dialog-konfirmasi_".
![2 2](https://user-images.githubusercontent.com/62318109/79639445-12f07180-81b6-11ea-9f9f-ad9ca8f9b5ae.JPG)

2. Tambahkan DialogKonfirmasiComponent pada EntryComponent di app.module.ts

![2 2](https://user-images.githubusercontent.com/62318109/79639493-66fb5600-81b6-11ea-8e6e-3d677a4ce72c.JPG)

3. Tambahkan import DialogKonfirmasiComponent pada app.component.ts dan juga fungsi untuk menampilkan dialog : 
![2 2](https://user-images.githubusercontent.com/62318109/79639578-ebe66f80-81b6-11ea-9d8e-1da295687d8b.JPG)

4.  Hapus semua code, lalu Tambahkan kode HTML pada file dialog-konfirmasi.component.html.

![2 2](https://user-images.githubusercontent.com/62318109/79640176-551bb200-81ba-11ea-9663-afd392393e72.JPG)

5. Tambahkan fungsi konfirmasi() pada dialog-konfirmasi.component.ts untuk memberikan nilai true saat pengguna menekan tombol Ya, Hapus!.

![2 2](https://user-images.githubusercontent.com/62318109/79640259-c6f3fb80-81ba-11ea-9bbd-270813db3e26.JPG)

_Problem : Berikan code tambahan pada fungsi konfirmasi di dialog-konfirmasi.component.ts yaitu "public dialogRef:MatDialogRef<DialogKonfirmasiComponent>" jika tidak akan terjadi error_

![2 2](https://user-images.githubusercontent.com/62318109/79640348-57cad700-81bb-11ea-976c-5ef766b55df1.JPG)

**Membuat Dialog Edit Data**

Dialog edit data dibuat untuk mengubah data yang telah diinputkan sebelumnya jika terjadi kesalahan. Kita akan membuat database sederhana yang tersedia pada server. Angular menyediakan modul agar aplikasi dapat berkomunikasi dengan server melalui HTTP. Kali ini kita akan membuat koneksi sederhana antara aplikasi Angular dengan server yang akan kita buat menggunakan PHP. 

**Membuat API menggunakan Codeigniter**

API (Application Programming Interface) adalah media yang digunakan untuk komunikasi antara aplikasi Angular dengan database. Untuk itu pada tahap ini kita memerlukan aplikasi xampp. install terlebih dahulu xampp pada perangkat.
Selain xampp kita juga akan menggunakan Framework PHP yaitu Codeigniter, Unduh dan install Codeigniter dari repositori github https://github.com/faridsurya/restapi_codeigniter3. Ekstraksi file aplikasi dan pindahkan pada folder htdocs pada XAMPP. Ubah nama folder menjadi rest-api.
![2 2](https://user-images.githubusercontent.com/62318109/79753128-a1dcc580-833f-11ea-8323-4431e4c61c90.JPG)

Langkah selanjutnya adalah mengatur koneksi HTTP angular. Kita akan membuat pengaturan pada aplikasi Angular agar terhubung dengan API Codeigniter. langkahnya sebagai berikut :
1. Memasang modul HTTP pada app.module.ts
![2 2](https://user-images.githubusercontent.com/62318109/79753369-039d2f80-8340-11ea-881f-6a7a60e63913.JPG)

2.  Membuat api.service.ts. Buka cmd, masuk ke folder project lalu jalankan perintah berikut _ ng g service api_

![2 2](https://user-images.githubusercontent.com/62318109/79753934-efa5fd80-8340-11ea-92d7-dbcdd913ed53.JPG)

3. Buka api.service.ts lalu tambahkan code dan fungsi berikut : 
![2 2](https://user-images.githubusercontent.com/62318109/79754315-8a9ed780-8341-11ea-9cfd-58c654af8ee3.JPG)

4.  Memanggil data pada server melalui komponen app.component.ts. Tambahkan kode berikut ini pada file app.component.ts.
![2 2](https://user-images.githubusercontent.com/62318109/79754527-e5d0ca00-8341-11ea-9bb4-f3bd56bea2f6.JPG)

5. Terdapat tiga bagian kode yang harus ditambahkan pada file app.component.ts. Kode this.getData() akan dieksekusi ketika halaman tersebut ditampilkan. Kode this.getData() akan mengeksekusi fungsi getData(). Fungsi tersebut memanggil this.api yang sudah dibuat pada tahap 4. Service yang dipanggil pada fungsi tersebut adalah fungsi status() yang memanggil data dari server http://localhost/rest-api/index.php/api/status.

6. Jalankan localhost:4200 pada browser, lalu periksa halaman console masuk ke menu network. refresh kembali halaman pada browser, perhatikan pada status. Jika bernilai "OK' maka rest-api sudah berjalan.
![1](https://user-images.githubusercontent.com/62318109/79755345-2aa93080-8343-11ea-926c-eea2f8dbce3f.JPG)

_Problem: jika terjadi error pada saat merefresh halaman browser, mungkin xampp belum dijalankan_
![2](https://user-images.githubusercontent.com/62318109/79755211-f33a8400-8342-11ea-83e8-51e531543a5f.JPG)

**Menyediakan Database Pada Server**

Langkahnya sebagai berikut : 
1.  Buatlah data dummy pada Mysql database. Buka aplikasi Phpmyadmin melalui browser dengan alamat localhost/phpmyadmin. Buatlah database baru dengan nama buku_alamat.
![2 2](https://user-images.githubusercontent.com/62318109/79755638-a5724b80-8343-11ea-96ca-e5275630ec52.JPG)

2. Inputkan 1 data sample sebagai berikut
![2 2](https://user-images.githubusercontent.com/62318109/79755820-e4080600-8343-11ea-8edf-aa5816cc9387.JPG)

3. Menyediakan data pada API Codeigniter agar API yang kita buat dapat membaca data yang tersimpan dalam Mysql database maka perlu dilakukan pengaturan koneksi database pada Codeigniter. Buka file pada application/config/database.php,  isikan buku_alamat pada atribut database sesuai dengan nama database yang sudah kita buat
![2 2](https://user-images.githubusercontent.com/62318109/79756201-7c05ef80-8344-11ea-95d6-1c3898e8265a.JPG)

4.  Buka file application/controllers/Api.php yang ada pada aplikasi API Codeigniter.
![2 2](https://user-images.githubusercontent.com/62318109/79756393-c2f3e500-8344-11ea-8aa3-0b49cffcae03.JPG)

**Menampilkan Data pada Aplikasi Angular**
Pada tahap ini kita akan menampilkan data yang tersedia pada API pada daftar alamat yang sudah kita buat sebelumnya di aplikasi Angular. Langkahnya sebagai berikut
1. Buka api.service.ts, lalu tambahkan code berikut 
![2 2](https://user-images.githubusercontent.com/62318109/79756675-2f6ee400-8345-11ea-8de5-886347a077c0.JPG)

2. Tambahkan juga code berikut pada app.component.ts.
![2 2](https://user-images.githubusercontent.com/62318109/79756806-6644fa00-8345-11ea-9fb4-9fae1bf7bbe9.JPG)

3. Buka browser, jalankan aplikasi buku-alamat lalu periksa apakah data alamat yang disediakan oleh API Codeigniter sudah tesedia dengan memeriksa Network pada Browser.
![2 2](https://user-images.githubusercontent.com/62318109/79757192-f125f480-8345-11ea-8d20-d9317e36e7b7.JPG)

4. Update code pada file app.component.html 
![2 2](https://user-images.githubusercontent.com/62318109/79757364-34806300-8346-11ea-955b-8874cdd908be.JPG)

5. Sehingga tampilan data pada halaman aplikasi sebagai berikut 
![2 2](https://user-images.githubusercontent.com/62318109/79757518-65609800-8346-11ea-94d6-f31e6d06c977.JPG)

**Menambahkan Data Baru**

Langkah-langkahnya sebagai berikut : 
1.  buka api.service.ts lalu update code seperti berikut
![2 2](https://user-images.githubusercontent.com/62318109/79758052-12d3ab80-8347-11ea-8b6c-8f8e92aa3306.JPG)

Fungsi simpan(data) akan mengirimkan data ke server dengan metode POST. Data tersebut akan diterima oleh aplikasi API Codeigniter melalui fungsi data_post() pada Class Api.php.

2. Buka file tambah-alamat.component.ts. lalu update code menjadi seperti berikut
![2 2](https://user-images.githubusercontent.com/62318109/79758561-bfae2880-8347-11ea-956f-e21aee4863f0.JPG)

ApiService digunakan untuk mengakses service yang menghubungkan aplikasi Angular dengan API Codeigniter yang terapat pada server. MatDialogRef digunakan untuk menutup dialog setelah data berhasil disimpan oleh fungsi simpan(data).

Parameter data pada fungsi simpan() diperoleh dari trigger tombol yang terdapat pada tambah-alamat.component.html. Parameter data tersebut merupakan objek yang berisi data-data formulir yang diisi oleh pengguna.

3. Buka tambah-alamat.component.html, lalu update codenya menjadi seperti berikut
![2 2](https://user-images.githubusercontent.com/62318109/79758831-19aeee00-8348-11ea-8a63-43b33890bd99.JPG)

Pada contoh ini, kita menggunakan [(ngModel)] untuk mengambil data input. Ada cara lain yakni menggunakan FormBuilder tapi hal itu akan kita gunakan untuk mengelola data dalam bentuk file (akan dibahas dalam cookbook lainnya).

Trigger penyimpanan diletakkan pada tombol pada saat di klik yakni dengan menjalankan fungsi simpan(data).

4. Buka app.module.ts. lalu update codenya menjadi seperti berikut
![2 2](https://user-images.githubusercontent.com/62318109/79759136-80cca280-8348-11ea-9d5e-6cb8760da915.JPG)

**Membuat List Daftar Alamat Otomatis Diperbarui**

Setelah dialog penambahan data ditampilkan dan pengguna sudah mengisi data lalu menyimpannya, dialog akan ditutup otomatis oleh perintah this.dialogRef.close(true);. Tapi setelah dialog tertutup data baru tersebut belum masuk ke daftar alamat. Untuk membuat data secara otomatis langkahnya sebagai berikut :
1. buka file app.component.ts, lalu tambahkan fungsi buatAlamat() seperti berikut 
![2 2](https://user-images.githubusercontent.com/62318109/79759503-f59fdc80-8348-11ea-9ad5-4e257d5d7cb8.JPG)

**Menampilkan Data**
 
Tahap ini kita akan menampilkan detail data yang tersimpan. Langkah-langkahnya sebagai berikut : 
1. sesuaiakan trigger pada tombol yang membuka dialog detail data pada file app.component.html
![2 2](https://user-images.githubusercontent.com/62318109/79759779-5202fc00-8349-11ea-973a-2773245301f4.JPG)

2. Buka app.component.ts lalu tambahkan fungsi berikut kedalam _export class AppComponent_
![2 2](https://user-images.githubusercontent.com/62318109/79760032-a7d7a400-8349-11ea-8ea9-45a2e83655b4.JPG)

3. Buka detail-alamat.component.ts dan sesuaikan kode menjadi seperti berikut
![2 2](https://user-images.githubusercontent.com/62318109/79760180-e53c3180-8349-11ea-9c51-3e4e1499476b.JPG)

Object data : any merupakan variabel yang dapat dibaca pada komponen HTML.

4.  Buka detail-alamat.component.html lalu update codenya menjadi seperti berikut 
![2 2](https://user-images.githubusercontent.com/62318109/79760414-35b38f00-834a-11ea-83dd-1ece48b60f27.JPG)

{{data.nama}} akan menampilkan variabel nama yang diperoleh dari list data. Nama atribut pada objek data merupakan nama atribut yang ada pada database.

**Memperbarui Data**

Untuk memperbarui data, kita akan menggunakan desain UI yang sama dengan fungsi penambahan data. Kita akan melakukan modifikasi pada file tambah-alamat.component.ts. Langkah-langkahknya sebagai berikut : 
1. Buka file app.component.html dan pastikan tombol Edit Data sudah memuat perintah untuk membuka dialog, dilengkapi dengan parameter item (editAlamat(item)).
![2 2](https://user-images.githubusercontent.com/62318109/79761519-c63e9f00-834b-11ea-8577-0f7d6d3d9266.JPG)

2. Update code pada app.component.ts sehingga fungsi untuk menampilkan dialog formulir menjadi seperti berikut
![2 2](https://user-images.githubusercontent.com/62318109/79761687-f8e89780-834b-11ea-9ffb-bee001cc8e18.JPG)

3. Update code pada tambah-alamat.component.ts menjadi seperti berikut 
![2 2](https://user-images.githubusercontent.com/62318109/79761821-26354580-834c-11ea-81cd-40ed55df8dcd.JPG)

Variabel data akan diisi oleh data detail alamat jika nilai variabel itemData bernilai null. Kita juga perlu melakukan modifikasi juga terhadap file app.component.ts untuk fungsi buatAlamat() agar fungsi simpan(data) memiliki dua fungsi yakni menambahkan data baru atau memperbarui data yang sudah ada

4. Update code pada app.component.ts menjadi seperti berikut  
![2 2](https://user-images.githubusercontent.com/62318109/79762030-64cb0000-834c-11ea-8301-849051fef75a.JPG)

Kondisional if(data.id == undefined) pada fungsi simpan(data) adalah untuk membedakan fungsu tambah baru atau pembaruan data. Jika variabel data tidak memiliki atribut id maka berarti formulir tersebut adalah formulir baru. 

**Menghapus Data**

Agar data bisa terhapus sepenuhnya dari database, langkah-lagkahnya sebagai berikut : 
1. modifikasi code pada app.component.ts. Tambahkan fungsi seperti berikut
![2 2](https://user-images.githubusercontent.com/62318109/79762297-c8edc400-834c-11ea-9100-6df93836370f.JPG)

**Mendistribusikan Aplikasi ke Website**
Tahap terakhir adalah mendistribusikan aplikasi Angular agar dapat dijalankan pada browser. Buka cmd lalu jalankan perintah _ng build --base-href ./_. Perintah tersebut akan menciptakan folder dist pada proyek Angular.
![2 2](https://user-images.githubusercontent.com/62318109/79762771-5cbf9000-834d-11ea-8691-a2d3274aa335.JPG)

File-file di atas merupakan file hasil deployment Angular yang dapat dijalankan di berbagai lingkungan misalnya web, ekstensi Chrome, aplikasi desktop, maupun aplikasi mobile. Pindahkan isi folder tersebut pada folder htdocs pada Xampp. Pastikan nama folder pada htdocs adalah buku-alamat. Akses melalui browser dengan alamat localhost/buku-alamat.

Maka hasil akhirnya seperti berikut
![2 2](https://user-images.githubusercontent.com/62318109/79762894-87114d80-834d-11ea-98a6-6daa7510d1a6.JPG)
![1](https://user-images.githubusercontent.com/62318109/79764191-3d296700-834f-11ea-92b9-937f2e2dab5e.JPG)
![2 2](https://user-images.githubusercontent.com/62318109/79764194-3f8bc100-834f-11ea-8756-825939f9d924.JPG)
![3](https://user-images.githubusercontent.com/62318109/79764203-4286b180-834f-11ea-8a41-4e7f15374487.JPG)
![4](https://user-images.githubusercontent.com/62318109/79764212-44e90b80-834f-11ea-9f18-f94112dac300.JPG)

**Tentang Penulis**

Nama: Rahman Hidayat

NIM: 1800016003

Prodi : Sistem Informasi

![IMG_9724](https://user-images.githubusercontent.com/62318109/79764755-fb4cf080-834f-11ea-879b-f867e3a83aa4.JPG)










 








