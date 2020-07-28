
***


Membuat project baru Angular dilakukan menggunakan command line (cmd) NodeJs. Jika menggunakan Windows perintahnya berikut:
* ng new admin-apl

<img width="182" alt="1" src="https://user-images.githubusercontent.com/62318676/88566256-f76fef00-d05f-11ea-9748-884634981589.PNG">

***
Dari perintah tersebut akan menghasilkan output:
* Would you like to add Angular routing? (y/N).
Maka  ketik y untuk membuat Angular Routing yang berfungsi untuk mengatur navigasi halaman.
<img width="214" alt="2" src="https://user-images.githubusercontent.com/62318676/88566263-f939b280-d05f-11ea-9114-e5a5fbbe942c.PNG">


Perintah ng new admin-apl akan menghasilkan folder baru bernama **admin-apl**.

Menerapkan Template dalam Aplikasi

**Memasang beberapa komponen UI kedalam aplikasi**

kita membuat folder buku-alamat, detail-alamat, dialog-alamat, login, material, tambah-alamat

<img width="501" alt="3" src="https://user-images.githubusercontent.com/62318676/88572552-88979380-d069-11ea-8791-6cc8bf672533.PNG">

<img width="418" alt="3 1" src="https://user-images.githubusercontent.com/62318676/88572549-87666680-d069-11ea-9fe6-966fa3d716ba.PNG">

***
kemudian ng serve, dan pastikan foldernya seperti berikut:

<img width="214" alt="4" src="https://user-images.githubusercontent.com/62318676/88572632-aa911600-d069-11ea-9ecb-1a7f525d3357.PNG">


***

Kemudian, memasang template untuk mengintegrasikan MD kedalam project Angular tulis perintah berikut ini:
* ng add @angular/material

kemudian pilih sesuai dengan yang kita inginkan

<img width="648" alt="5" src="https://user-images.githubusercontent.com/62318676/88573151-81bd5080-d06a-11ea-8d56-ecd87e26e432.PNG">

**Memasang Template**
Material desain dapat diakses melalui http://material.angular.io. Untuk mengintegrasikan MD kedalam project Angular tulis perintah berikut ini:

* ng add @angular/material

MD memberikan 4 pilihan tema yang dapat kita pilih. Selain pilihan tema, MD juga menyediakan pilihan untuk memasukkan library untuk animasi.


<img width="648" alt="5" src="https://user-images.githubusercontent.com/62318676/88573151-81bd5080-d06a-11ea-8d56-ecd87e26e432.PNG">

***
Memasang Material Design

Kemudian isikan dengan kode berikut :

<img width="960" alt="6" src="https://user-images.githubusercontent.com/62318676/88573414-e7114180-d06a-11ea-9d10-1a47952eee5b.PNG">

<img width="960" alt="6 1" src="https://user-images.githubusercontent.com/62318676/88573423-eb3d5f00-d06a-11ea-8637-cdb11db137f3.PNG">

<img width="960" alt="6 2" src="https://user-images.githubusercontent.com/62318676/88573426-ec6e8c00-d06a-11ea-885a-ff9dec5ed035.PNG">
 

***
Kemudian membuat desain buku-alamat , berikut kodingannya :
buku-alamat.css

<img width="508" alt="7" src="https://user-images.githubusercontent.com/62318676/88615241-b9a0b400-d0bb-11ea-8e72-6b80fa7be819.PNG">

buku-alamat.component.html
<img width="960" alt="7 1" src="https://user-images.githubusercontent.com/62318676/88615219-b3123c80-d0bb-11ea-9940-bdf497f02f1b.PNG">

<img width="960" alt="7 1 1" src="https://user-images.githubusercontent.com/62318676/88615211-af7eb580-d0bb-11ea-9c0d-194190219a00.PNG">

buku-alamat.component.ts dan juga buat fungsi untuk pemanggilan componenya agar bisa melakukan perintah CRUD buat seperti berikut

<img width="960" alt="7 2" src="https://user-images.githubusercontent.com/62318676/88615234-b73e5a00-d0bb-11ea-9c1e-25c1662a24c7.PNG">

<img width="960" alt="7 2 2" src="https://user-images.githubusercontent.com/62318676/88615223-b4436980-d0bb-11ea-89d2-978f3908422e.PNG">

<img width="960" alt="7 2 3" src="https://user-images.githubusercontent.com/62318676/88615230-b6a5c380-d0bb-11ea-980a-aa7db9870be6.PNG">

buku-alamat.component.spac.ts

<img width="960" alt="7 3" src="https://user-images.githubusercontent.com/62318676/88615236-b86f8700-d0bb-11ea-84e4-a85604542ebc.PNG">


***
kemudian kita mulai menseting detail alamat seperti berikut :

detail-alamat.component.html

<img width="960" alt="8" src="https://user-images.githubusercontent.com/62318676/88615751-c1ad2380-d0bc-11ea-89a1-1d262dcbaf27.PNG">

detail-alamat.component.ts

<img width="960" alt="8 1" src="https://user-images.githubusercontent.com/62318676/88615756-c2de5080-d0bc-11ea-8f28-cb40c4baff26.PNG">


detail-alamat.component.spac.ts

<img width="960" alt="8 3" src="https://user-images.githubusercontent.com/62318676/88615759-c40f7d80-d0bc-11ea-8048-106e9f378f8c.PNG">


***
Kemudian membuat desain dialog-konfirmasi , berikut kodingannya :

dialog-konfirmasi.html

<img width="960" alt="9" src="https://user-images.githubusercontent.com/62318676/88621400-8580bf80-d0ca-11ea-9a95-aad07e541600.PNG">

dialog-konfirmasi.ts

<img width="960" alt="9 1" src="https://user-images.githubusercontent.com/62318676/88621405-8c0f3700-d0ca-11ea-9444-6475b58da36b.PNG">


***
Kemudian membuat desain tambah-alamat , berikut kodingannya :

<img width="960" alt="11" src="https://user-images.githubusercontent.com/62318676/88627600-bbc43c00-d0d6-11ea-91bf-dece8c020128.PNG">

tambah-alamat.componen.ts dan buat fungsi untuk menyimpan data, 

<img width="960" alt="11 1" src="https://user-images.githubusercontent.com/62318676/88627587-b7981e80-d0d6-11ea-8a4a-c1d8f046cd5f.PNG">

<img width="960" alt="11 2" src="https://user-images.githubusercontent.com/62318676/88627593-b961e200-d0d6-11ea-9589-ecf06933e8b8.PNG">


***

**Membuat api**
Berikutnya adalah membuat api.service.ts dengan menjalankan perintah berikut:

ng g service api

Berikut kode pada api.service.ts.

<img width="960" alt="13" src="https://user-images.githubusercontent.com/62318676/88633763-a273bd80-d0df-11ea-86ab-af90b7bfb944.PNG">

Setting bagian app-routing.module.ts untuk melakukan link, agar bisa berpindah halaman, kodenya sebagai berikut:

<img width="960" alt="13 1" src="https://user-images.githubusercontent.com/62318676/88633768-a43d8100-d0df-11ea-9a82-068a35e24e5f.PNG">

<img width="960" alt="13 2" src="https://user-images.githubusercontent.com/62318676/88633773-a6074480-d0df-11ea-8b60-e0b5d9f3b400.PNG">


***

Kemudian ng serve, lalu tuliskan localhost:4200 pada browser

<img width="673" alt="14" src="https://user-images.githubusercontent.com/62318676/88634678-e61af700-d0e0-11ea-95ea-b907facf2361.PNG">

<img width="960" alt="14 1" src="https://user-images.githubusercontent.com/62318676/88634694-ec10d800-d0e0-11ea-8fdc-c83c52541edd.PNG">


Jika kita masuk tanpa mengisikan data user dan password maka akan keluar alert. Jika kita hanya memasukkan username/ password saja, alert juga akan keluar. 

<img width="960" alt="15" src="https://user-images.githubusercontent.com/62318676/88635167-8ec95680-d0e1-11ea-83f8-019d94febd2f.PNG">

Berikut tampilan buku alamat
<img width="960" alt="15 1" src="https://user-images.githubusercontent.com/62318676/88635177-91c44700-d0e1-11ea-8f05-17d2dc759d89.PNG">


***
**Membuat Rest-Api dengan ci 3**

Yang di butuhkan CodeIgniter 3 dan Database

Kemudian buka sql-yog / php myadmin lalu buat database baru

<img width="746" alt="16" src="https://user-images.githubusercontent.com/62318676/88636730-8245fd80-d0e3-11ea-8498-5ba3c309b9f8.PNG">

isi tabel di sesuaikan dengan data yang di inginkan :  

<img width="808" alt="16 1" src="https://user-images.githubusercontent.com/62318676/88636743-84a85780-d0e3-11ea-90d1-a551e446eeee.PNG">

Kemudian download CI3 pada link berikut : https://codeigniter.com/download
<img width="960" alt="16 2" src="https://user-images.githubusercontent.com/62318676/88636753-870ab180-d0e3-11ea-8b21-6c0d87ce4611.PNG">

lalu letakkan file pada folder htdoc:
<img width="758" alt="16 3" src="https://user-images.githubusercontent.com/62318676/88636718-7fe3a380-d0e3-11ea-8716-743270999bc1.PNG">

Buka file pada application/config/database.php dan isikan buku_alamat pada atribut database sesuai dengan nama database yang sudah kita buat pada langkah pertama.

<img width="447" alt="51" src="https://user-images.githubusercontent.com/62318676/79032642-476e9700-7bd2-11ea-8ac9-637a86eae269.PNG">

Berikutnya buka file application/controllers/Api.php yang ada pada aplikasi API Codeigniter.

<img width="456" alt="52a" src="https://user-images.githubusercontent.com/62318676/79032645-489fc400-7bd2-11ea-9e8f-d4e48a1be46a.PNG">

<img width="494" alt="52b" src="https://user-images.githubusercontent.com/62318676/79032646-49d0f100-7bd2-11ea-8867-51d35f6ed730.PNG">


***

Selanjutnya buat file api.php di controller, isinya sepbagai berikut:

<img width="200" alt="17" src="https://user-images.githubusercontent.com/62318676/88637922-fa60f300-d0e4-11ea-97d1-1713cdd5c2aa.PNG">

Disini kita buat api untuk menghubungkan angular buku-tamu kita ke database, agar bisa melakukan perintah CRUD. Berikut perintahnya :

<img width="960" alt="17 1" src="https://user-images.githubusercontent.com/62318676/88637926-fb922000-d0e4-11ea-8431-9ab89aa37e37.PNG">

<img width="960" alt="17 2" src="https://user-images.githubusercontent.com/62318676/88637929-fcc34d00-d0e4-11ea-9b93-cbdea0803a1e.PNG">


***
Mencoba Memasukkan data seperti berikut :

<img width="960" alt="18" src="https://user-images.githubusercontent.com/62318676/88638562-db169580-d0e5-11ea-9d42-393b23b12842.PNG">

Data berhasil di tambahkan 
<img width="960" alt="18 1" src="https://user-images.githubusercontent.com/62318676/88638568-dc47c280-d0e5-11ea-9e59-4780bf70f96d.PNG">

Dan berikut outputnya :
<img width="815" alt="18 2" src="https://user-images.githubusercontent.com/62318676/88638559-d94cd200-d0e5-11ea-8be6-1febe50fe2fd.PNG">


