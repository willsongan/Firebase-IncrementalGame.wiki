# Technical Design Document
Firebase-IncrementalGame

## Content Version History <a name="contentVer"></a>

|    Time    | Ver | Author | Changes |
| ---------- | --- | ------ | ------- |
| 06/10/2021 | 0.0 | Willson | Initial Document |
| 06/10/2021 | 0.1 | Willson | Introduction & Technical Overview |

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
    * [2.5.1. Technical Specification](#techSpec)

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
| Assets | .png | image used in game |
| Code script | .cs | game script |


## 2.5. Technical Code <a name="techCode"></a>
### 2.5.1. Technical Specification <a name="techSpec"></a>
| **platform** | Android Mobile |
| **Programming Language** | C# |

# 3. Technical Feature
## 3.1. Fitur A
### 3.1.1. Solution 1
### 3.1.2. Solution 2
### 3.1.3. Selected Implementation
## 3.2. Fitur B
### 3.2.1. Solution 1
### 3.2.2. Solution 2
### 3.2.3. Selected Implementation


# 4. Technical Design
## 4.1. Class Diagram
Diagram class yang digunakan dalam game adalah sebagai berikut.

## 4.2. Activity Diagram
Diagram aktivitas untuk menggambarkan alur permianan dalam Firebase-IncrementalGame adalah sebagai berikut.

# 5. Administrative Data
## 5.1. Server


## 5.2. Database


## 5.3. Other


# 6. Reusable Codes
Dokumentasikan seluruh reusable code dalam project bila ada

## 6.1. Modul A
### 6.1.1. Description
### 6.1.2. How To Use
# 7. Other Notes