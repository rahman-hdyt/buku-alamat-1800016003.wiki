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

** Membuat Desain UI**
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


