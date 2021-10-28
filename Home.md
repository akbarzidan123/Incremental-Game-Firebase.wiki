# Technical Design Document
## Incremental Game FireBase

### Content version history
[Content Version History](https://drive.google.com/file/d/1BAknUgGQeznEz43n7n8LagmseYMqzxzA/view?usp=sharing)
| Time        | Ver  | Author| Changes                     |
| ----------- |:----:|:-----:|-----------------------------|
| 12-09-2021  | V1.0 | Zidan | Impelentasi incremental game|
| 30-09-2021  | V1.1 | Zidan | Implementasi local save     |
| 1-10-2021   | V1.2 | Zidan | Impelentasi cloud save      |


## 1 Introduction
Incremental Game merupakan sebuah game “Tap-Tap” yang mengharuskan player untuk men-tap sebuah area agar player tersebut mendapatkan gold. Game ini bisa disimpan secara local/cloud

### 1.1 Purpose & Objective
Incremental game ditargetkan kepada player yang memiliki banyak waktu luang dan ingin meningkatkan kecepatan jarinya dalam men-tap.
Tujuan utama pada game ini  adalah untuk men-tap sebanyak-banyaknya agar player mendapatkan gold lalu meng-upgrade resource yang tersedia.

### 1.2	Project Scope
Pada game ini fitur-fitur yang akan diimplementasikan:
•	Tap-Area
•	Upgrade resource
•	Save/Load Data game dengan firebase(cloud)

## 2 Technical Overview

### 2.1	Target System Requirements
Platform/OS: Android 4.1 API level 16
RAM:  512MB

### 2.2	Tools Used
[Tools Used](https://drive.google.com/file/d/1FuipykZkwZjXpA_1VoGEWDbIZfJCFjo9/view?usp=sharing)
| Users  | Tool              | Use       | 
| ------ |:-----------------:|:---------:|
| Zidan  | Unity             | 2018.3.3f1| 
| Zidan  | Firebase_Unity_SDK| 8.3.0     |


### 2.3	Engines & Middleware
Game ini dibuat menggunakan Unity2D Engine. Komponen button, tap area pada game ini juga menggunakan fitur Object pada unity untuk mempermudah pekerjaan.

### 2.4	File Format
[File Format](https://drive.google.com/file/d/1p4FvZRv3hox_BLYkPhg2pybBNXP22DOa/view?usp=sharing)

### 2.5	Technical Code
### 2.5.1 Technical specification
[Technical Specification](https://drive.google.com/file/d/1MfsJWtz1XEFws2NTJqXBIHb8VKHuAZ91/view?usp=sharing)

## 3 Technical Feature
### 3.1	Tap-Area
Pada game incremental ini ada sebuah area yang dikhususkan untuk men-tap agar mendapatkan coin.
### 3.1.1 Implementasi 1 – Membuat Panel khusus men-tap
Dibuat sebuah panel khusus untuk menjadi tempat tap.
### 3.1.2 Solution 2
### 3.1.3 Selected Implementation
Membuat panel khusus men-tap, nantinya panel ini akan menampung sebuah gambar Coin pada tap-area ini

### 3.2	Upgrade Resource
Upgrade resource merupakan fitur untuk meng-upgrade resource player agar player dapat mendapatkan koin lebih saat men-tap atau idle.
### 3.2.1 Membuat panel khusus untuk menyimpan tombol upgrade
Membuat panel khusus untuk menyimpan tombol upgrade. Tombol ini dibuat dengan fitur unity yaitu Gameobject > UI > Button.
### 3.2.2 Solution 2
### 3.2.3 Selected Implementation
Membuat panel baru khusus untuk menyimpan tombol upgrade. Panel ini sangat berfungsi untuk memisahkan antara tap-area dengan upgrade resource.

## 4 Technical Design
### 4.1	Class Diagram
[Class diagram](https://drive.google.com/file/d/178VHsIlxCMv5QnB-EBozPU-hLiAcjFNL/view?usp=sharing)
### 4.2	Activity Diagram
[Activity diagram](https://drive.google.com/file/d/1KV_Tk6fxJVUxXJz0ii2AQMmWYNtsx1m6/view?usp=sharing)

## 5 Administrative Data
To be inform

## 6 Reusable Codes
### 6.1	User Data Manager
### 6.1.1 Description
Modul ini digunakan untuk mengimplementasikan Save & load data. Jika player melakukan aksi tertentu maka data akan disave, lalu jika player ingin memainkan ulang game tersebut maka data player akan diload sesuai dengan hasil save yang terakhir

Module ini terdirir dari class UserDataManager.cs

### 6.1.2 How to Use

Bila ada class yang ingin men-save sebuah progress gamaenya maka tambahkan class UserDataManager pada atrribute class tersebut. Kemudian panggil method save untuk men-save progress game tersebut.

## 7 Other Notes