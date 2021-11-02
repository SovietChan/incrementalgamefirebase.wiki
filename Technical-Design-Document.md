# Content History Version
| Time  | Ver | Author | Changes/Improvement
| ------------- | ------------- | ------------- | ------------- |
| 30/10/2021  | 0.01 | Bintang Fathur Rahman | Core Gameplay
| 01/11/2021  | 0.02  | Bintang Fathur Rahman | Firebase Analytic, Cloud Save |

# 1. Introduction
Incremental Game juga dikenal sebagai game clicker, cookie clicker, atau game tap, adalah video game yang alur permainannya terdiri dari pemain yang melakukan tindakan sederhana seperti mengklik layar berulang kali untuk menghasilkan in game currency pemain yang dapat digunakan untuk meningkatkan tingkat perolehan pemain.

## 1.1 Purpose & Objective
membeli dan meningkatkan penghasilan setiap resource yang ada untuk selalu memajukan progress dan meningkatkan pendapatan pemain.

## 1.2 Project Scope
Beberapa fitur yang ada dalam game ini antara lain:
* Coin Tap/Clicking
* Unlock dan Upgrade Resource
* Auto collect per-detik
* Achievement
* Local & Cloud Save System
* Firebase Analytic

# 2. Technical Overview

## 2.1 Target System Requirements
* Platform: Android
* RAM: 512

## 2.2 Tool Used
| Users | Tool | Use |
| ------------- | ------------- | ------------- |
| Programmer | Unity | Game Programming and Third Party Integration |
| Programmer | Firebase | Cloud Save and Analytic |

## 2.3 Engines & Middleware
Game ini dibuat dengan menggunakan Game Engine Unity dan menggunakan Firebase sebagai tools untuk menyimpan save game dan melakukan analytic

## 2.4 File Format
| Category | Format | Use |
| ------------- | ------------- | ------------- |
| Sprites | .png | In game sprites |
| Script | .cs | Game Script |
| Prefab | .prefab | Prefabs |
| Scene | .unity | Game Scene |

## 2.5 Technical Code
* Platform : Android
* Programming Language : C#

# 3. Technical Feature
## 3.1 Coin Tap/Clicking
Objek koin dapat di tekan atau di tap untuk menambah jumlah koin yang dikumpulkan.
### 3.1.1 Tap Area
Menyediakan area dimana player dapat melakukan tap untuk menambah jumlah koin. TapArea ini akan diberikan OnPointerDown yang akan memanggil method CollectByTap dari GameManager.
### 3.1.2 Tap Text
Menampilkan jumlah koin yang didapat setelah melakukan tap atau click pada Tap Area dengan melakukan instantiate gameobject text pada lokasi tap.

## 3.2 Unlock dan Upgrade Resource
Resource berguna untuk memberikan pendapatan pasif dan meningkatkan jumlah koin yang didapat pada saat melakukan CollectByTap.
### 3.2.1 Resource List
Menampilkan daftar resource menggunakan vertical scroll layout.
### 3.2.2 Resource Unlock and Upgrade
Sebelum resource dapat diupgrade pemain diharuskan untuk melakukan unlock untuk setiap resource dengan harga yang sudah ditetapkan. Pemain juga dapat meningkatkan penghasilan setiap resource dengan cara melakukan upgrade.

## 3.3 Auto collect per-detik
Pemain akan mendapatkan pemasukan pasif berdasarkan dari resource mana saja yang sudah dibuka dan level dari setiap resource yang ada.

## 3.4 Achievement
Pemain akan mendapatkan achievement berdasarkan resource mana yang diunlock. Sistem achievement ini sendiri melakukan observe pada setiap resource dan akan terpanggil apabila ada resource yang diunlock.

## 3.5 Local & Cloud Save system
Pemain dapat save dan load progress menggunakan save system.
### 3.5.1 Local Save
Local save dibuat dengan membuat file JSon yang menyimpan jumlah koin pemain dan kondisi setiap resource pada state itu. Local save akan dimuat pada saat game dijalankan.
### 3.5.2 Cloud Save
Local save akan diupload ke firebase storage menggunakan module firebase storage nantinya player akan diberikan pilihan antara memuat save game dari local atau cloud.

## 3.6 Firebase Analytic
Firebase Analytic memungkinkan developer untuk melakukan tracking pada aktivitas user tergantung dari parameter apa saja yang ingin di track.

# 4. Technical Design
## 4.1 Class Diagram
![](https://i.ibb.co/MDhvVYM/Class-Diagram1.png)

## 4.2 Activity Diagram
![](https://i.ibb.co/bFzwGVh/Class-Diagram-Page-2-drawio.png)

# 5. Administrative Data
## 5.1 Other

| Category | Value | Note |
| ------------- | ------------- | ------------- |
| Google Firebase | bintangfr99@gmail.com | Email untuk mengakses Firebase |
| Username | Bintang Fathur Rahman | Repository Owner |