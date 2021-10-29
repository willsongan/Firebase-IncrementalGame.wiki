# Technical Design Document
Firebase-IncrementalGame

## Content Version History <a name="contentVer"></a>

|    Time    | Ver | Author | Changes |
| ---------- | --- | ------ | ------- |
| 06/10/2021 | 0.0 | Willson | Initial Document |
| 06/10/2021 | 0.1 | Willson | Introduction & Technical Overview |
| 06/10/2021 | 0.2 | Willson | Table of content, Technical feature, design, administrative data |
| 06/10/2021 | 0.3 | Willson | Class diagram & Activity diagram |
| 07/10/2021 | 0.4 | Willson | Final edit |
| 29/10/2021 | 0.5 | Willson | Fix activity diagram & administrative data |

# Table of contents
* [Content Version History](#contentVer)
* [1. Introduction](#intro)
  * [1.1. Purpose & Objective](#objective)
  * [1.2. Project Scope](#scope)
* [2. Technical Overview](#techOverview)
  * [2.1. Target System Requirements](#sysRequirement)
  * [2.2. Tools Used](#toolsUsed)
  * [2.3. Engines & Middleware](#engine)
  * [2.4. File Format](#format)
  * [2.5. Technical Code](#techCode)
* [3. Technical Feature](#techFeature)
  * [3.1. Auto-Collect System](#f1)
  * [3.2. Upgrade Level](#f2)
  * [3.3. Unlock Resources](#f3)
  * [3.4. Achievement](#f4)
  * [3.5. Load from Local](#f5)
  * [3.6. Load from Cloud (Firebase)](#f6)
* [4. Technical Design](#techDesign)
  * [4.1. Class Diagram](#classDiag)
  * [4.2. Activity Diagram](#actDiag)
* [5. Administrative Data](#adminData)
  * [5.1. Firebase Service](#ad1)
  * [5.2. Firebase Data](#ad2)

# 1. Introduction <a name="intro"></a>
Firebase-IncrementalGame adalah sebuah idle-clicker game dimana player mendapatkan koin dengan hanya meng-click/tap ataupun hanya dengan meninggalkannya. Player juga dapat menaikkan koin yang didapatkan per klik/tap atapun per detik dengan meng-upgrade resources yang ada. Pada game ini diimplementasikan firebase sehingga data game player dapat disimpan secara cloud / online

## 1.1. Purpose & Objective <a name="objective"></a>
Firebase-IncrementalGame ditujukan kepada player casual yang ingin mengisi waktu luang. pada game ini memiliki objective untuk mendapatkan koin sebanyak mungkin agar player dapat mengupgrade resource untuk menambahkan banyak koin yang didapatkan.

## 1.2. Project Scope <a name="scope"></a>
Pada game ini akan diimplementasikan fitur=fitur sebagai berikut
* Auto-collect system
* Upgrade level
* Unlock resources
* Achievement
* Load from local
* Load from cloud (firebase)

# 2. Technical Overview <a name="techOverview"></a>
## 2.1. Target System Requirements <a name="sysRequirement"></a>
Platform/OS : Android 4.1 API level 16
RAM: 512MB

## 2.2. Tools Used <a name="toolsUsed"></a>
| Users | Tool | Use |
| --- | --- | --- |
| Prog | Java SDK | jdk_v1.8.0 and jre_v1.8.0 |
| Prog | Unity | Ver 2018.3.18f1 |
| Prog | Firebase Unity SDK | FirebaseAnalytics.unitypackage and FirebaseStorage.unitypackage |

## 2.3. Engines & Middleware <a name="engine"></a>
Game ini akan dibuat menggunakan Unity2D game engine.

## 2.4. File Format <a name="format"></a>
|  |  |  |
| --- | --- | --- |
| Assets | .png | image used in game |
| Code script | .cs | game script |


## 2.5. Technical Code <a name="techCode"></a>
### 2.5.1. Technical Specification
|  |  |
| --- | --- |
| **Platform** | Android Mobile |
| **Programming Language** | C# |

# 3. Technical Feature <a name="techFeature"></a>
## 3.1. Auto-Collect System <a name="f1"></a>
Pada game, coin akan didapatkan secara otomatis atau dengan kata lain secara *idle*.
### 3.1.1. Solution 1 - Menggunakan update method Unity dalam object GameManager
Pada update unity dalam object GameManager akan memanggil method yang memberi koin pada player per frame.
### 3.1.2. Selected Implementation
implementasi yang digunakan adalah menggunakan update method Unity pada object GameManager untuk mengatur koin yang didapatkan selama idle karena scope fitur ini sangat sederhana untuk dibuat.

## 3.2. Upgrade Level <a name="f2"></a>
Pada game, player dapat mengupgrade resources yang akan menaikkan banyak coin yang akan didapatkan per klik/tap ataupun waktu.
### 3.2.1. Solution 1 - Menambahkan fitur upgrade level pada object GameManager
Object gamemanager akan ditambahkan fungsionalitas untuk upgrade level resources dan langsung menambahkan koin yang didapatkan
### 3.2.2. Solution 2 - Membuat object untuk mengatur upgrade level
Membuat object baru untuk mentrack level resources dan mengupgrade level dan koin yang didapatkan pada gameManager
### 3.2.3. Selected Implementation
Menambahkan fitur upgrade level pada object GameManager karena resources sudah langsung diatur oleh gameManager dan tidak perlu membuat game object yang berbeda. Fitur upgrade level juga bersifat statis dan tidak ada yang perlu diatur.

## 3.3. Unlock Resources <a name="f3"></a>
Pada game, player dapat meng-unlock resources lain setelah membayar biaya unlocknya. setelah meng-unlock suatu resource, resource lain akan muncul.
### 3.3.1. Solution 1 - Membuat fitur unlock resources pada object GameManager
Object gamemanager akan ditambahkan fitur untuk menampung jenis resources dan fitur untuk mengunlock resources ketika resources sebelumnya telah diunlock
### 3.3.2. Solution 2 - Membuat object untuk mengatur unlock resources
membuat object baru untuk mengatur resources, jenis resources, dan fitur unlock resources.
### 3.3.3. Selected Implementation
Implementasi menggunakan fitur unlock resources pada object gameManager karena pada game ini fitur lain menggunakan singleton pattern.

## 3.4. Achievement <a name="f4"></a>
Pada game, player akan mendapatkan achievement setiap kali meng-unlock resources.
### 3.4.1. Solution 1 - Membuat fitur achievement pada object GameManager
Object gamemanager akan ditambahkan fitur achievement yang didapatkan setiap resources di unlock oleh player.
### 3.4.2. Solution 2 - Membuat object untuk mengatur achievement
Membuat object baru untuk mengatur fitur achievement yang akan mendengarkan gameManager ketika suatu resource diunlock.
### 3.4.3. Selected Implementation
Implementasi menggunakan fitur achievement pada object gameManager karena pada game ini menggunakan singleton pattern.

## 3.5. Load From Local <a name="f5"></a>
Pada game, player dapat melanjutkan bermain gamenya secara offline.
### 3.5.1. Solution 1 - Menggunakan playerprefs unity
menggunakan playerprefs yang berupa kelas yang menyimpan preferensi Pemain di antara sesi permainan. playerprefs menyimpan nilai string, float, dan integer ke dalam registery platform pengguna.
### 3.5.2. Solution 2 - Menggunakan JSON serialisable Scriptable Object
karena data pada scriptable object tidak dapat diubah setelah dibuild, maka diperlukan serialisation dalam bentuk JSON untuk save/load data pemain.
### 3.5.3. Selected Implementation
implementasi menggunakan playerprefs unity untuk menyimpan preferensi dan data pemain karena json serialisable scriptable object tidak melakukan auto-save.

## 3.6. Load From Cloud (Firebase) <a name="f6"></a>
Pada game, player dapat melanjutkan bermain gamenya secara online.
### 3.6.1. Solution 1 - menggunakan firebase
menggunakan firebase storage untuk save/load data player secara online.
### 3.6.3. Selected Implementation 
implementais menggunakan firebase untuk save/load data player secara online karena servis firebase gratis, tidak ada limitasi waktu dan lebih dari cukup untuk scope game ini.

# 4. Technical Design <a name="techDesign"></a>
## 4.1. Class Diagram <a name="classDiag"></a>
Diagram class yang digunakan dalam game adalah sebagai berikut.
![ClassDiagram](https://github.com/willsongan/Firebase-IncrementalGame/blob/main/ClassDiagram.jpg)

## 4.2. Activity Diagram <a name="actDiag"></a>
Diagram aktivitas untuk menggambarkan alur permainan dalam Firebase-IncrementalGame adalah sebagai berikut.
![ActivityDiagram](https://github.com/willsongan/Firebase-IncrementalGame/blob/main/ActivityDiagram.jpg)

# 5. Administrative Data <a name="adminData"></a>
## 5.1 Firebase Service <a name="ad1"></a>
menggunakan google firebase service
## 5.2 Firebase Data <a name="ad2"></a>
|  |  |
| --- | --- |
| Storage Type | Firebase Storage |
| Storage Bucket | gs://dilo---incremental-game-8893e.appspot.com/ |
| Project ID | dilo---incremental-game-8893e |
| Project Number | 735783949669 |