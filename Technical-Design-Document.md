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

Langkah Penyelesaian

### 3.2 Passive Gold
Gold akan terus bertambah seiring jalannya waktu.

Langkah Penyelesaian

### 3.3 Upgrade Click for Gold Value
Menambahkan jumlah pendapatan gold ketika klik koin.

Langkah Penyelesaian

### 3.4 Unlock and Upgrade Role for Passive Gold
Menambahkan jumlah pendapatan gold seiring jalannya waktu.

Langkah Penyelesaian

### 3.5 Local Save & Load
Melakukan save dan load progress gold dan unlockable resources pada device pengguna.

Langkah Penyelesaian

### 3.6 Cloud Save & Load
Melakukan save dan load progress gold dan unlockable resources pada layanan cloud Firebase.

Langkah Penyelesaian

### 3.9 Firebase Analytics
Menampilkan analisis pengguna lewat platform Firebase.

Langkah Penyelesaian

## 4 Technical Design
### 4.1 Class Diagram

### 4.2 Activity Diagram

## 5 Administrative Data
### 5.1 Server
| Item | Value | Note |
|------|-------|------|
| Host IP | |
| Domain name | |
| Username | |
| Password | |

### 5.2 Database
| Item | Value | Note |
|------|-------|------|
| Host IP | |
| Domain name | |
| Server username | |
| Server password | |
| DB username | |
| DB password | |

## 6 Reusable Codes

## 7 Other Notes