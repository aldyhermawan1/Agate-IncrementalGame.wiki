## Content Version History

| Time       | Ver | Author        | Changes/improvement                               |
|------------|-----|---------------|---------------------------------------------------|
| 12-09-2021 | 0.0 | Aldy Hermawan | First full games with level, achievement, and all |
| 02-10-2021 | 0.1 | Aldy Hermawan | Adding local save features.                       |
| 03-10-2021 | 0.2 | Aldy Hermawan | Adding cloud save and analytics using Firebase.   |

## 1. Introduction
Incremental game merupakan sebuah game idle clicker yang memberi pemain reward dalam bentuk gold yang bisa didapatkan dengan cara menekan gold ataupun dengan menggunakan passive income. Game ini menggunakan fitur unlock level dengan gold yang telah didapatkan sebelumnya. Jadi secara garis besar merupakan game yang memungkinkan pemainnya mengumpulkan gold untuk dihabiskan pada fitur upgrade level passive income dan jumlah gold/klik sehingga bisa mendapatkan gold yang lebih banyak.

### 1.1 Purpose & Objective
Incremental game ditargetkan untuk pemain casual yang memainkan game pada waktu kosong ataupun sambil mengerjakan hal lain, dan menyukai fitur achievement pada sebuah game.
Tujuan utama pada game ini adalah mengumpulkan gold sebanyak-banyaknya dengan cara melakukan unlock dan upgrade level dengan gold yang sudah didapatkan sebelumnya, dan dengan melakukan hal tersebut dapat membantu pemain untuk mendapatkan lebih banyak gold ke depannya. 

### 1.2 Project Scope
* Penambahan gold ketika melakukan klik pada ikon koin.
* Penambahan gold secara passive seiring berjalannya waktu.
* Melakukan upgrade pada fitur klik koin untuk meningkatkan jumlah koin yang didapatkan.
* Melakukan unlock pada role tertentu untuk meningkatkan jumlah koin yang didapatkan seiring berjalannya waktu.
* Memberikan feedback Achievement kepada pemain.
* Melakukan save progress jumlah gold dan resources yang telah di-unlock dan di-upgrade pada device pengguna.
* Melakukan load progress dari save file yang sudah disimpan dari device pengguna.
* Melakukan save progress jumlah gold dan resources yang telah di-unlock dan di-upgrade pada layanan cloud Firebase.
* Melakukan load progress dari save file yang sudah disimpan dari layanan cloud Firebase.
* Menampilkan analisis dari pengguna yang memainkan game dengan layanan Firebase.

## 2. Technical Overview
### 2.1 Target System Requirements
**Platform/OS** : Android 4.1 API Level 16

### 2.2 Tools Used
| Users | Tool         | Version    |
|-------|--------------|------------|
| Prog  | Unity        | 2018.3.3f1 |
| Prog  | Java SDK     | 1.8.0_282  |
| Prog  | Firebase SDK | 8.3.0      |

### 2.3 File Format
| Name | Format | Desc |
|------|--------|------|
| **Assets** | .png | Image used in game |
| **Code Script** | .cs | Game script |

### 2.4 Technical Code
| Name | Desc |
|------|------|
| **Platform** | Android Mobile |
| **Programming Language** | C# |

## 3 Technical Feature
### 3.1 Click for Gold
Ketika ikon koin diklik maka jumlah gold akan ditambah.

Membuat sebuah Game Object yang diberi sprites koin. Lalu pada dibuat sebuah kelas bernama TapArea yang berfungsi untuk melakukan cek apakah pemain melakukan klik koin pada area yang sudah ditentukan atau tidak. Jika iya maka akan memanggil fungsi CollectByTap pada GameManager yang berisi kode untuk melakukan penambahan gold sesuai jumlah gold yang sudah ditentukan. Buat juga sebuah Game Object baru yang berfungsi sebagai feedback ke pemain berbentuk text penambahan gold jika pemain melakukan klik pada koin. 

### 3.2 Passive Gold
Gold akan terus bertambah seiring jalannya waktu.

Fungsi ini dibuat pada kelas GameManager dan ditaruh pada bagian Update sehingga gold akan terus ditambahkan seiring berjalannya waktu. Digunakan juga fungsi Time.unscaledDeltaTime untuk menghitung waktu yang berjalan pada Update. Jika waktu telah melewati 1 detik maka jumlah gold kita akan ditambahkan sebanyak AutoCollectPercentage.

### 3.3 Upgrade Click for Gold Value
Menambahkan jumlah pendapatan gold ketika klik koin.

Pada kelas ResourceController yang mengatur UI bagian resource tambahkan fungsi UpgradeLevel yang bertugas untuk meng-upgrade resource Click ke level selanjutnya. Upgrade dilakukan jika pemain memiliki gold sebanyak UpgradeCost * Level Upgrade, dimana UpgradeCost akan ditentukan pada kelas Singleton GameManager. Setelah pemain klik tombol Upgrade maka level akan ditambahkan dan gold akan dikurangi sebanyak cost yang sudah dihitung, lalu jumlah pendapatan klik akan ditambahkan sesuai dengan level yang dimiliki.

### 3.4 Unlock and Upgrade Role for Passive Gold
Menambahkan jumlah pendapatan gold seiring jalannya waktu.

Pertama tentukan resource apa saja yang akan bisa di Unlock oleh pemain, seperti nama, unlock cost, upgrade cost, dan outputnya. Kemudian tambahkan beberapa kode pada kelas ResourceController seperti berikut.
 - Tambahkan fungsi UnlockResource yang bertugas untuk melakukan unlock pada resource yang diinginkan. Ketika tombol resource di klik dan gold mencukupi maka resource akan di unlock. Setelah itu maka resource selanjutnya akan ditampilkan. Resource yang ditampilkan hanya 1 saja dan jika sudah di unlock maka akan ditampilkan resource selanjutnya.
 - Implementasikan juga fitur Upgrade pada fitur Upgrade Click pada fitur ini untuk menambahkan level pada resource yang sudah di unlock.

### 3.5 Achievement
Memberikan feedback achievement kepada pemain ketika telah melewati beberapa kondisi tertentu.

Pertama buatlah sebuah UI yang menampilkan judul achievement dan juga deskripsinya yang hanya akan ditampilkan selama 3 detik setelah achievement di unlock. Kemudian buatlah sebuah kelas Singleton AchievementController yang berisi kode untuk menampilkan, unlock, dan mengatur achievement. Kemudian tambahkan achievement apa saja yang bisa di unlock dengan fitur Serializable. Pada game ini tipe achievement yang bisa di-unlock hanya pada Unlock Resource maka tambahkan kode untuk memanggil fungsi ini pada fungsi UnlockResource di GameManager.

### 3.6 Local Save & Load
Melakukan save dan load progress gold dan unlockable resources pada device pengguna.

Kelas UserProgressData dibuat untuk menampung jumlah gold dan resources yang sudah di unlock beserta levelnya. Kemudian dibuat kelas static UserDataManager yang berisi fungsi Load dan Save. 
* Pada fungsi Save, data UserProgressData akan diubah menjadi file JSON dan setelah itu akan ditambahkan ke PlayerPrefs dengan kunci "Progress". 
* Pada fungsi Load, akan dilakukan pengecekan pada PlayerPrefs apakah kunci "Progress" sudah ada apa belum, jika tidak ada maka fungsi Save akan dipanggil untuk membuat file save baru, jika ada maka file save yang sudah ada akan diambil dan progress diterapkan kembali. 
* Dibuat juga sebuah scene baru yang berfungsi sebagai tempat melakukan load save file, dan jika sudah selesai maka akan langsung dipindahkan ke scene utama.
* Ubah beberapa script pada kelas GameManager dan ResourceController untuk mengambil info gold dan resources dari UserDataManager.
* Panggil fungsi save pada fungsi unlock resource, upgrade resource, dan penambahan gold.

### 3.7 Cloud Save & Load
Melakukan save dan load progress gold dan unlockable resources pada layanan cloud Firebase.

Pertama project ini didaftarkan ke Firebase, dan lakukan konfigurasi sesuai aturan pada situs Firebase. Setelah itu lakukan import custom package dari Firebase yaitu FirebaseStorage dan lakukan resolve. Setelah itu lakukan setup pada console Firebase di bagian storage dan berikan akses read dan write secara public. Kemudian ubah beberapa komponen UI pada scene loading sehingga pemain bisa memilih untuk load data dari device atau cloud. Kemudian ubah beberapa pada kelas UserDataManager seperti berikut.
* Import firebase kedalam kode
* Ubah nama fungsi Load menjadi LoadFromLocal dan ubah juga pada beberapa fungsi di kelas lain yang memanggil fungsi ini
* Buat fungsi LoadFromCloud yang berfungsi untuk mengambil save file dari Firebase Storage. Tentukan bahwa size max hanyalah 1MB. Setelah berhasil mengambil save file dari cloud, lakukan save local ke device agar save file bisa sinkron. Jika tidak ada data di cloud, maka load data dari local.
* Pada fungsi save lakukan juga upload save file ke cloud sehingga save file local dan cloud bisa sinkron.

### 3.8 Firebase Analytics
Menampilkan analisis pengguna lewat platform Firebase.

Import custom package dari Firebase yaitu FirebaseAnalytics dan lakukan resolve. Lalu buatlah kelas AnalyticsManager yang melakukan log event pada gameplay seperti upgrade dan unlock resources, gold juga akan disimpan pada properties. Panggil fungsi pada kelas ini ke fungsi Upgrade, Unlock, dan Save (hanya untuk gold).

## 4 Technical Design
### 4.1 Class Diagram
![Class Diagram](https://github.com/aldyhermawan1/Agate-IncrementalGame/blob/CloudSave/UMLClassDiagram.png?raw=true)

### 4.2 Activity Diagram
![Activity Diagram](https://github.com/aldyhermawan1/Agate-IncrementalGame/blob/CloudSave/UMLActivityDiagram.png?raw=true)

## 5 Administrative Data

### 5.1 Database
| Item | Value | Note |
|------|-------|------|
| Domain name | console.firebase.google.com |
| Server username | email |
| Server password | password |
| DB username | email |
| DB password | password |