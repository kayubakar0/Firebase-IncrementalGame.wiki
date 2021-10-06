# Link file Pdf
<a href="https://drive.google.com/file/d/1HUcXH3iuZBcvnd6q-nxsDSYfbZOFwYGN/view?usp=sharing"> Technical Design Document </a>



# **Content version history**

|**Time**|**Ver**|**Author**|**Changes/improvement**|
| :- | :- | :- | :- |
|**11-09-2021**|0.0|Adrian|Initial Document|
|**03-10-2021**|1.0|Adrian|Penambahan Fitur : Save progress di local dan cloud|


# 1. **Introduction**

Game Incremental adalah sebuah game dimana player bertujuan untuk mengupgrade setiap resource yang ada untuk selalu memajukan progress-nya. Di sini kita akan menggunakan elemen tap-tap untuk menghasilkan gold yang memperkaya player. 

## 1.1 ***Purpose & Objective***

Game Incremental ditargetkan untuk pemain casual yang menginginkan game simple untuk mengisi waktu luang. Target utama game ini adalah mendapatkan gold sebanyak banyaknya. Pemain akan bisa mengupgrade banyak gold yang bisa didapatkan tiap detik. Pemain juga dapat menggunakan upgrade kemampuan yang tersedia.

## 1.2 ***Project Scope***

Pada game ini akan diimplementasikan fitur-fitur berikut:

- Penambahan Gold perdetik secara otomatis
- Mendapatkan gold setiap tap
- Fitur upgrade untuk menambah banyak gold yang akan didapat setiap tap
- Fitur achievement
- Penyimpanan local
- Penyimpanan cloud di Firebase

# 2. **Technical Overview**
##    2.1 ***Target System Requirements***
**Platform/OS**: Android 4.2
**RAM**: 512 MB

## 2.3 ***Tools Used***

|**Users**|**Tool**|**Use**|
| :-: | :-: | :-: |
|**Prog**|Java SDK|**Jdk\_v15.0.2 and jre\_v15.0.2**|
|**Prog**|Unity|**Ver 2018.4.36f1**|
|**Prog**|Firebase|**firebase\_unity\_sdk\_8.3.0**|

## 2.4 ***Engines & Middleware***
Game ini akan dibuat dengan menggunakan Unity2D game engine. Physics dalam game pun akan menggunakan fitur Physics2D dari Unity untuk mempermudah pengerjaan.

## 2.5 ***File Format***

|**Name**|**Type**|**Use**|
| :-: | :-: | :-: |
|**Assets**|.png|Image used in game|
|**Code Script**|.cs|Game Script|
|**Sound**|.wax, .mp3|BGM, SFX|

## 2.5. ***Technical Code***

### **2.5.1    Technical specification**

|**Type**|**Description**|
| :- | :- |
|**Platform :**|Android Mobile|
|**Programming language :**|C#|



# 3. **Technical Feature**
##    3.1 ***Auto Collect Gold***

Pada game Incremental gold player akan secara otomatis mendapatkan gold setiap detik tanpa harus tap sebanyak 10% dari banyak coin yang dihasilkan setiap 1 tap.

### 3.1.1 **Implementation 1 – Game Manager**

Game manager yang telah di set akan mengerjakan fungsi auto-collect tiap detik. Dalam functionnya, sudah ada penghitung gold dan juga ada ditambahkan ke property total gold.

### 3.1.2 **Selected Implementation**

Karena hanya hanya ada 1 implement, maka gunakan yang pertama

## 3.2 ***Local Save***

Load data savegame dari Local storage.

### 3.2.1 **PlayerPrefs**  

Load data menggunakan PlayerPrefs. Data yang akan di load dalam bentuk JSON, maka kita perlu konversi ke class UserProgressData. Jika tidak didapatkan key datanya, maka perlu dibuatkan key baru dan load permainan baru.

### 3.2.2 **Selected Implementation**

Selected Implementation 1 yaitu playerPrefs karena lebih cepat pengerjaannya dan sudah didukung oleh Unity.

## 3.3 ***Cloud Save***

Load data dari cloud yang disimpan pada platform firebase

#### **3.3.1. Implementation 1 – FireBase**
Dapatkan cloud storage-nya terlebih dahulu. Kemudian dapatkan datanya dalam bentuk JSON. Lalu konversi data JSON tersebut ke class UserProgressData. Jika berhasil mendapatkan file JSON, maka dapat meload scene permainannya. Jika tidak berhasil mendapatkan file JSON, maka load game dari local storage.



# 4. **Technical Design**
##    4.1 ***Class Diagram***
[[https://github.com/kayubakar0/Firebase-IncrementalGame/blob/File-kurang/Diagram%20coding.png]]


## 4.2 ***Activity Diagram***
[[https://github.com/kayubakar0/Firebase-IncrementalGame/blob/File-kurang/Digram%20model.png]]

# 5. **Administrative Data**
##    5.1. ***Database***

|Item|Value|Note|
| :-: | :-: | :-: |
|Email Firebase|111201912248@mhs.dinus.ac.id|Nama email yang dipakai|
|Domain name|Console.Firebase.com|Website yang menyimpan save data|
|Server username|Dilo – Incremental Game|Nama server yang dipakai|

# 6. **Reusable Codes**

*Dokumentasikan seluruh reusable code dalam project bila ada.*

- GameManager.cs -> digunakan untuk pengaturan button, upgrade
- AchievementController.cs -> mengatur popup tingkatan, menambah notifikasi, dan kelas tingkat achievement
- ResourceController.cs -> digunakan untuk mengatur prefabs, info gold dan collect

# 7. **Other Notes**

*Notes lain yang perlu dicatat dalam project yang ada.*

