### saya akan membuat tugas UAS TEKWEB sebuah web app menggunakan angular + codeiginter 4 yang di dalamnya memuat operasi CRUD

### Langkah-langkah yang harus dilakukan adalah:


       ### 1. Membuat component login, todo, material

![image](https://user-images.githubusercontent.com/62319394/88663110-3c019600-d105-11ea-92e8-86e283af3ea6.png)

       ### didalam material.ts kita buat kodenya seperti ini

![image](https://user-images.githubusercontent.com/62319394/88663449-d530ac80-d105-11ea-8607-2e863b5ce5a2.png)
![image](https://user-images.githubusercontent.com/62319394/88663491-e679b900-d105-11ea-9504-dd9b20d6509f.png)

      ### lalu masukan kode seperti ini didalam module.ts
![image](https://user-images.githubusercontent.com/62319394/88663626-19bc4800-d106-11ea-9924-54982c9df978.png)
![image](https://user-images.githubusercontent.com/62319394/88663736-3f495180-d106-11ea-8f45-f781b8a39121.png)

     ### Untuk memudahkan navigasi antar halaman maka kita perlu untuk mengatur routingnya.
     ### Buka app-routing.module.ts kemudian import LoginComponent dan TodoComponent.

![image](https://user-images.githubusercontent.com/62319394/88664629-8e43b680-d107-11ea-9f24-f7b6ca5c252a.png)

     ### Membuat desain UI halaman utama
     ### Lanjut ke file login.component.html kita akan membuat tampilan form login sederhana, kodenya adalah berikut.

![image](https://user-images.githubusercontent.com/62319394/88664992-1de96500-d108-11ea-8300-dc5364da66e5.png)

     ### tambahkan css pada login.component.css dengan kode css berikut.
![image](https://user-images.githubusercontent.com/62319394/88665116-4f623080-d108-11ea-98c1-9f308ce944dc.png)

     ### Selanjutnya buka file login.component.ts lalu masukkan kode seperti ini
![image](https://user-images.githubusercontent.com/62319394/88665191-71f44980-d108-11ea-8d84-50aae33e4758.png)

     ### Kemudian kita lanjut mengatur tampilan halaman todo, 
     ### buka todo.component.html kemudian tambahkan kode html berikut.
![image](https://user-images.githubusercontent.com/62319394/88665434-d0b9c300-d108-11ea-819a-46f0b0d3aeea.png)

      ### Jangan lupa tambahkan css pada todo.component.css
![image](https://user-images.githubusercontent.com/62319394/88665650-2aba8880-d109-11ea-89a5-4d382bef2c15.png)

      ### uka tambah-data.component.html dan tambahkan kode berikut untuk mengatur tampilannya.
![image](https://user-images.githubusercontent.com/62319394/88665795-648b8f00-d109-11ea-8ca6-44fb7967c52c.png)

     ### pada todo.component.ts tambahkan kode berikut.
![image](https://user-images.githubusercontent.com/62319394/88666070-c21fdb80-d109-11ea-9d19-e6f963f04f80.png)
![image](https://user-images.githubusercontent.com/62319394/88666147-dcf25000-d109-11ea-8ec9-36de9f618f05.png)

     ### Sebelumnya silahkan buat databasenya terlebih dahulu, disini saya membuat database dengan nama rest_ci4 
     ### lalu di dalamnya saya buat sebuah tabel dengan nama todo yang memiliki 4 kolom(id[auto increment], judul, deskripsi,
     ### jadwal_selesai) jangan lupa juga untuk isi datanya.
![image](https://user-images.githubusercontent.com/62319394/88666829-cb5d7800-d10a-11ea-847c-0e4e7bbfc45d.png)


     ### Lalu Koneksikan ke database dan koneksi kan dgn res=api yang sudah dibuat waktu itu
lalu testingg.. 

![image](https://user-images.githubusercontent.com/62319394/88667294-5fc7da80-d10b-11ea-9c5d-1d31a8d57f31.png)



