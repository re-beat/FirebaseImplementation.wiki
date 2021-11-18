# Technical Design Document

## Content Version History
`<table>
<tr>
 <th>Time</th>
 <th>Ver</th>
 <th>Author</th>
 <th>Changes</th>
</tr>
<tr>
 <td>06-11-2021</td>
 <td>0.0</td>
 <td>Muhammad Raihan Rahman</td>
 <td>Initiate Game</td>
</tr>
<tr>
 <td>07-11-2021</td>
 <td>0.1</td>
 <td>Muhammad Raihan Rahman</td>
 <td>Implementation fitur save game</td>
</tr>
</table>`
## 1. Introduction
Incremental Game merupakan sebuah game casual yang mengharuskan player untuk melakukan tap pada layar sebanyak mungkin untuk mendapatkan koin. Koin itu kemudian bisa ditukarkan dengan beberapa upgrade pada pemain seperti tap otomatis, penambahan koin ditiap tap, dan upgrade lainnya.

### 1.1 Purpose & Objective

Target utama dalam game ini adalah mendapatkan koin sebanyak mungkin dan menukarkannya dengan upgrade sehingga player dapat mendapatkan koin lagi dengan mudah.

### 1.2 Project Scope
Pada game ini akan diimplementasikan fitur-fitur sebagai berikut
* Penambahan koin setiap kali player melakukan tap
* Pneambahan koin secara otomatis setiap penambahan waktu
* Penukaran koin dengan upgrade item
* Memunculkan upgrade item baru setiap melakukan pembelian item
* Penyimpanan data pada lokal dan firebase

## 2. Technical Overview
### 2.1 Target System Requirements
**Platform/OS** : Android 4.1 API Level 16

### 2.3 Tools Used
<table>
<tr>
 <th>Users</th>
 <th>Tool</th>
 <th>Version</th>
</tr>
<tr>
 <td>Prog</td>
 <td>Unity</td>
 <td>2018.3.3</td>
</tr>
<tr>
 <td>Prog</td>
 <td>Firebase</td>
 <td>8.3.0</td>
</tr>
</table>

### 2.3 File Format
<table>
<tr>
 <th>Name</th>
 <th>Format</th>
 <th>Desc</th>
</tr>
<tr>
 <td>Assets</td>
 <td>PNG</td>
 <td>Image Used in Game</td>
</tr>
<tr>
 <td>Code Scripts</td>
 <td>cs</td>
 <td>game scripts</td>
</tr>
</table>


### 2.4 File Format
<table>
<tr>
 <th>Name</th>
 <th>Desc</th>
</tr>
<tr>
 <td>Platform</td>
 <td>Android Mobile</td>
</tr>
<tr>
 <td>Programming Language</td>
 <td>C#</td>
</tr>
</table>

## 3. Technical Feature

### 3.1 Getting gold by tap

Player bisa menambah koin mereka dengan cara melakukan tap pada layar. Untuk membuat fitur ini dibuat sebuah object yang diberi asset coin, gambar coin dibuat berputar pada sumbu z agar terlihat lebih menarik. Kemudian object coin tersebut diberi sebuah object bernama tap area yang dibuat transparan, area ini yang akan ditap oleh player untuk mendapatkan coin

### 3.2 Getting gold passively

Player bisa mendapatkan koin secara pasive. Setiap detik player akan mendapatkan koin sejumlah yang telah ditentukan, jumlah koin yang didapatkan player setiap detik bisa ditambah dengan cara membeli item yang akan meningkatkan passive coin dari player. Untuk membuat fitur ini digunakan fungsi Time.unscaledDeltaTime dan fungsi akan digunakan untuk mengupdate jumlah koin setiap 1 detik

### 3.3 Upgrade item

Player bisa membeli item yang akan membantu player untuk mengumpulkan koin lebih mudah untuk selanjutnya. beberapa item ini adalah penambahan koin passive , pembelian karyawan, dan penambahan koin dari tapping. Setelah player membeli item, player bisa meningkatkan performa dari item tersebut dengan cara mengupgrade dengan harga yang lebih mahal. ada beberapa fungsi yang perlu dibuat untuk mengimplementasikan fitur ini. Yang petama adalah UnlockResource, fungsi ini akan mengunlock resource yang sudah dibeli, jika resource sudah dibeli maka item selanjutnya akan ditampilkan. kemudian fitur upgrade, fitur ini digunakan untuk mengupgrade item yang telah dibeli pada fitur unlockresource

### 3.4 Penyimpanan data
Penyimpanan data bisa dilakukan secara local ataupun online, penyimpanan online akan disimpan pada database firebase yang akan dibuat. Beberapa data yang perlu disimpan adalah jumlah gold dan item yang telah dibeli. ada beberapa fungsi yang akan dibuat pada fitur ini
* fungsi save untuk menyimpan file json 
* fungsi load yang akan digunakan untuk mengambil data pada file json yang berisi progress dari player.
* Pembuatan sebuah scene baru sebgai halaman loading untuk menunggu proses pemngambilan data
* masukan fungsi update data pada beberapa fungsi di GameManager yang melakukan update pada koin dan item.
* Melakukan setup pada proses database firebase
* mengimport sdk dari firebase ke dalam project
* membuat fungsi loadfromcloud dan fungsi untuk upload data ke cloud


## 4 Technical Design

### 4.1 Class Diagram
![Class Diagram](/re-beat/FirebaseImplementation/blob/master/ClassDiagram.drawio(1).png?raw=true)
[Class Diagram](https://drive.google.com/file/d/1ucOV1OA32JOAWqdNOP8DsDLvSmClWsSF/view?usp=sharing)
### 4.2 Activity Diagram
![Activity Diagram](/re-beat/FirebaseImplementation/blob/master/Flowchart.drawio.png?raw=true)
## Administrative Data

### 5.1 Database
`<table>
<tr>
 <th>Item</th>
 <th>Value</th>
 <th>Note</th>
</tr>
<tr>
 <td>Domain name</td>
 <td>Console.firebase.google.com</td>
 <td></td>
</tr>
<tr>
 <td>server username</td>
 <td>incrementalgame-c201f</td>
 <td></td>
</tr>
<tr>
 <td>server password</td>
 <td>password</td>
 <td></td>
</tr>
<tr>
 <td>email</td>
 <td>11181061@student.itk.ac.id</td>
 <td></td>
</tr>

<tr>
 <td>password</td>
 <td></td>
 <td></td>
</tr>
</table>`