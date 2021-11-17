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
 <td>Platform/td>
 <td>Android Mobile</td>
</tr>
<tr>
 <td>Programming Language</td>
 <td>C#</td>
</tr>
</table>