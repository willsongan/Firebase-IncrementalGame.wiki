# Technical Design Document
Firebase-IncrementalGame

## Content Version History <a name="contentVer"></a>

|    Time    | Ver | Author | Changes |
| ---------- | --- | ------ | ------- |
| 06/10/2021 | 0.0 | Willson | Initial Document |
| 06/10/2021 | 0.1 | Willson | Introduction & Technical Overview |
| 06/10/2021 | 0.2 | Willson | Table of content, Technical feature, design, administrative data |
| 06/10/2021 | 0.3 | Willson | Class diagram & Activity diagram |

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
* [5. Administrative Data](#adminData)
* [6. Reusable Codes](#reCode)
* [7. Other Notes](#etc)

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
Platform/OS : Android 4.1 API level 29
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
### 3.1.1. Solution 1
### 3.1.2. Solution 2
### 3.1.3. Selected Implementation
## 3.2. Upgrade Level <a name="f2"></a>
Pada game, player dapat mengupgrade resources yang akan menaikkan banyak coin yang akan didapatkan per klik/tap ataupun waktu.
### 3.2.1. Solution 1
### 3.2.2. Solution 2
### 3.2.3. Selected Implementation
## 3.3. Unlock Resources <a name="f3"></a>
Pada game, player dapat meng-unlock resources lain setelah membayar biaya unlocknya. setelah meng-unlock suatu resource, resource lain akan muncul.
### 3.3.1. Solution 1
### 3.3.2. Solution 2
### 3.3.3. Selected Implementation
## 3.4. Achievement <a name="f4"></a>
Pada game, player akan mendapatkan achievement setiap kali meng-unlock resources.
### 3.4.1. Solution 1
### 3.4.2. Solution 2
### 3.4.3. Selected Implementation
## 3.5. Load From Local <a name="f5"></a>
Pada game, player dapat melanjutkan bermain gamenya secara offline.
### 3.5.1. Solution 1
### 3.5.2. Solution 2
### 3.5.3. Selected Implementation
## 3.6. Load From Cloud (Firebase) <a name="f6"></a>
Pada game, player dapat melanjutkan bermain gamenya secara online.
### 3.6.1. Solution 1
### 3.6.2. Solution 2
### 3.6.3. Selected Implementation 

# 4. Technical Design
## 4.1. Class Diagram
Diagram class yang digunakan dalam game adalah sebagai berikut.
* [ClassDiagram](https://github.com/willsongan/Firebase-IncrementalGame/blob/main/ClassDiagram.jpg)

## 4.2. Activity Diagram
Diagram aktivitas untuk menggambarkan alur permainan dalam Firebase-IncrementalGame adalah sebagai berikut.
* [ActivityDiagram](https://github.com/willsongan/Firebase-IncrementalGame/blob/main/ActivityDiagram.png)

# 5. Administrative Data
menggunakan firebase service.

# 6. Reusable Codes
Dokumentasikan seluruh reusable code dalam project bila ada

## 6.1. Modul A
### 6.1.1. Description
### 6.1.2. How To Use
# 7. Other Notes