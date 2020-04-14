## Sedikit penjelasan tentang angular dan codeigniter
Angular adalah AngularJS adalah open source web application framework. Ini awalnya dikembangkan tahun 2009 oleh Misko Hevery dan Adam Abrons. dan sekarang dikelola oleh Google. Sedangkan codeigniter adalah  aplikasi sumber terbuka yang berupa kerangka kerja PHP dengan model MVC untuk membangun situs web dinamis dengan menggunakan PHP. CodeIgniter memudahkan pengembang web untuk membuat aplikasi web dengan cepat dan mudah dibandingkan dengan membuatnya dari awal.

## Langkah-Langkah Membuat Aplikasi Buku Alamat
**1. Pertama adalah melakukan instalasi angular di PC** 
Untuk langkah instalasi sudah dijelaskan di praktikum sebelumnya pada repositori tekweb_1800016003.

**2. Membuat Project Baru Melalui Command Prompt**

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

**3. Memasang framework untuk desain UI**

Ada beberapa framework yang bisa digunakan, namun pada kesempatan kali ini kita menggunakan framework Material Desain (MD). Untuk memasang framework Material Desain dapat dilakukan dengan membuka CMD, buka folder lokal tempat project, lalu masukkan perintah :  ng add @angular/material.
![3 1](https://user-images.githubusercontent.com/62318109/79222731-46fc2780-7e82-11ea-9eb9-c09295d7fa93.JPG)
pada saat proses installasi, MD akan memberikan pilihan tema source code. Pilih salah satu lalu tekan enter
![3 1](https://user-images.githubusercontent.com/62318109/79222916-9c383900-7e82-11ea-8340-bb3c231c2c11.JPG)
Selain itu MD juga menyediakan pilihan untuk memasukkan library untuk animasi.
