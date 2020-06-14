### Welcome to the Praktikum-Enam wiki!

**1. Latihan 1**
<br><br>![latihan1](https://github.com/latifah016/Praktikum-Enam/blob/master/IMG_20200614_094424.JPG)

- Kode Program
`<html>
	<head><title>Form Biodata</title></head>
		<body>
			<form action="data.php" method="post">
			<center><b>FORM MAHASISWA</B></CENTER>
			<hr><table border=0>
			<tr>
			<td>NIM</td>
			<td>:</td>
			<td ><input type=text name=NIM size=50></td>
			</tr>

			<tr>
			<td>Nama</td>
			<td>:</td>
			<td><input type=text name=Nama size=50></td>
			</tr>

			<tr>
			<td>Jenis Kelamin</td>
			<td>:</td>
			<td><input type=radio name=JK value=Laki-laki>Laki-laki<input type=radio name=JK value=Perempuan>Perempuan</td>
			</tr>

			<tr>
			<td>Program Studi</td>
			<td>:</td>
			<td>
			<select name="Studi">
			<option value="SI">Sistem Informasi</option>
			<option value="MTK">Matematika</option>
			<option value="FIS">Fisika</option>
			<option value="BIO">Biologi</option>
			</select></td>
			</tr>

			<tr> </tr>
			<tr> </tr>
			<tr> </tr>

			<tr>
			<td> </td>
			<td> </td>
			<td align="right"><input type="submit" name="Submit" value="Submit">
			<input type="reset" name="Teu janten" value="Cancel">
			</td>
			</tr>

			</form>
			</table>

		</body>

</html>`

- Kode program data.php

![](https://github.com/latifah016/Praktikum-Enam/blob/master/03.PNG)
`
<?php?>
	<br><br>
	<table width='500' height='150' border='1' >
	<tr>
		<td> <b>NIM</b></td>
		<td>100116007</td>
	</tr>
	<tr>
		<td><b>NAMA</b></td>
		<td>Budi Setiawan</td>
	</tr>
	<tr>
		<td><b>JENIS KELAMIN</b></td>
		<td>Laki-laki</td>
	</tr>
	<tr>
		<td><b>PROGRAM STUDI</b></td>
		<td>Sistem Informasi</td>
	</tr>
	</table>
`
<br><br>
- tampilan Latihan1
<br>
* ![](https://github.com/latifah016/Praktikum-Enam/blob/master/13.PNG)
* ![](https://github.com/latifah016/Praktikum-Enam/blob/master/14.PNG)

<br><br>
2. Latihan Dua
<br><br>
![latihan2](https://github.com/latifah016/Praktikum-Enam/blob/master/IMG_20200614_094510.JPG)

- Kode Program Latihan2

`<html>
<head><title></title></title></head>
	<body>
		<FORM ACTION="mhs.php" method="POST">
			NIM:<input type="text" name="NIM"><br><br>
			NAMA:<input type="text" name="NAMA"><br><br>

			Jenis Kelamin:<br>
			<input type="radio" name="Kelamin" value="L">Laki-laki<br>
			<input type="radio" name="Kelamin" value="P">Prempuan<br>

			Alamat	:<br>
			<textarea name="Alamat" rows="2" cols="50"></textarea><br>
			Program Studi:
			<select name="PRODI">
				<option value="FIS">FISIKA
				<option value="BIO">BIOLOGI
				<option value="MAT">MATEMATIKA
				<option value="SI">SISTEM INFORMASI
			</select>

			<br>
			Bahasa Pemprograman yang dikuasai:	<br>
			<input type="CHECKBOX" name="PASCAL/DELPHI" value="NO">PASCAL/DELPHI<br>
			<input type="CHECKBOX" name="C/C++" value="NO">C/C++<br>
			<input type="CHECKBOX" name="Visual Basic" value="NO">Visual Basic<br>
			<input type="SUBMIT" value="Kirim"><br>
		</FORM>
	</body>
</html>` 

- Kode program mhs.php
![](https://github.com/latifah016/Praktikum-Enam/blob/master/06.PNG)

`<?php?>
	<br><br>
	<table width='900' height='200' border='1' >
	<tr>
		<td width='200' height='5'> <b>NIM</b></td>
		<td width='500'> 02016007</td>
	</tr>
	<tr>
		<td><b>NAMA</b></td>
		<td>Budi</td>
	</tr>
	<tr>
		<td><b>JENIS KELAMIN</b></td>
		<td>Laki-laki</td>
	</tr>
	<tr>
		<td><b>ALAMAT</b></td>
		<td>Jl Kapas 9 Yogyakarta</td>
	</tr>
	<tr>
		<td><b>PROGRAM STUDI</b></td>
		<td>Sistem Informasi</td>
	</tr>
	<tr>
		<td><b>BAHASA PEMPROGRAMAN YANG DI KUASAI</b></td>
		<td>C++</td>
	</tr>

	</table>
`
<br><br>
- tampilan latihan2
* ![](https://github.com/latifah016/Praktikum-Enam/blob/master/15.PNG)
* ![](https://github.com/latifah016/Praktikum-Enam/blob/master/16.PNG)

<br><br>
3. Program PHP bisa di jalankan, jika di jalan kan pada XAMPP. Berikut Langkah Langkahnya :
* Copy latihan1.html, latihan2.hmtl, data.php, dan msh.php ke folder htdoc pada xampp kemudian buat folder baru dan cocy file tadi
* Jalankan xampp contol panel, start apache
* buka brouser tetikan localhost/web/latihan1.html  untuk menjalankan file latihan1.html dan localhost/web/latihan2.html untuk menjalankan file latihan2

<br> <br>
* ![](https://github.com/latifah016/Praktikum-Enam/blob/master/08.PNG)
<br>

*  ![](https://github.com/latifah016/Praktikum-Enam/blob/master/09.PNG)
<br>

*  ![](https://github.com/latifah016/Praktikum-Enam/blob/master/10.PNG)
<br>

*  ![](https://github.com/latifah016/Praktikum-Enam/blob/master/11.PNG)
<br>


*  ![](https://github.com/latifah016/Praktikum-Enam/blob/master/12.PNG)