Nama: Adellia Rezqi Salmabillah

NIM: 312410395

Kelas: TI 24 A.3
 Informatika – Universitas Pelita Bangsa

Praktikum: Pemrograman Web – Lab 5

 Tujuan

Membuat script JavaScript untuk melakukan validasi input pada form, agar data yang dimasukkan pengguna sesuai format yang benar sebelum dikirim ke server.

 Kode Program
<!DOCTYPE html>
<html>
<head>
  <title>Validasi Form</title>
  <script>
    function validasiForm() {
      let nama = document.forms["myForm"]["nama"].value;
      let email = document.forms["myForm"]["email"].value;
      let umur = document.forms["myForm"]["umur"].value;

      if (nama === "") {
        alert("Nama harus diisi!");
        return false;
      }

      let polaEmail = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
      if (!polaEmail.test(email)) {
        alert("Format email tidak valid!");
        return false;
      }

      if (umur === "" || isNaN(umur) || umur <= 0) {
        alert("Umur harus berupa angka positif!");
        return false;
      }

      alert("Form berhasil dikirim!");
      return true;
    }
  </script>
</head>
<body>
  <h2>Formulir Pendaftaran</h2>
  <form name="myForm" onsubmit="return validasiForm()">
    <label>Nama:</label><br>
    <input type="text" name="nama"><br><br>

    <label>Email:</label><br>
    <input type="text" name="email"><br><br>

    <label>Umur:</label><br>
    <input type="text" name="umur"><br><br>

    <input type="submit" value="Kirim">
    <input type="reset" value="Reset">
  </form>
</body>
</html>

 Penjelasan Program

Fungsi validasiForm() dijalankan ketika tombol Submit ditekan.

Program akan memeriksa:

Kolom nama tidak boleh kosong.

Kolom email harus sesuai format email (user@domain.com).

Kolom umur harus berupa angka positif.

Jika ada kesalahan, muncul pesan alert dan form tidak terkirim.

Jika semua benar, muncul pesan “Form berhasil dikirim!”

 Contoh Hasil Program

Tampilan form validasi saat dijalankan di browser:

 Langkah Praktikum

Buat file dengan nama validasi.html.

Tulis kode program di atas.

Jalankan menggunakan browser (misalnya Chrome).

Coba input data kosong atau format salah untuk melihat pesan validasi.

Simpan hasil screenshot dengan nama validasi.png.

Upload file validasi.html, validasi.png, dan README.md ke repository GitHub Lab5Web.

 Kesimpulan

Validasi form dengan JavaScript membantu memastikan data yang dikirim oleh pengguna sudah benar dan sesuai format yang diinginkan, sehingga dapat mengurangi kesalahan input pada aplikasi web.