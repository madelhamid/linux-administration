# Project: Linux Administration

Oleh: **Muhammad**

Dokumentasi instalasi Ubuntu Server di VirtualBox, manajemen user, group & permission, serta instalasi Nginx.

📄 [Versi PDF](docs/Sesi4_DevOps_Muhammad.pdf)

## Part 1 : Instalasi & Konfigurasi Ubuntu Server

### Install Virtual Box

Buka Website Resmi Oracle VirtualBox (https://www.virtualbox.org/wiki/Downloads)

![Screenshot 1](images/01.png)

Download VirtualBox sesuai OS laptop/PC. Karena device saya menggunakan OS Windows, maka saya memilih Windows Hosts.

![Screenshot 2](images/02.png)

Jalankan Installer VirtualBox

![Screenshot 3](images/03.png)

Ikuti proses instalasi sampai selesai dengan menekan tombol “Next”

![Screenshot 4](images/04.png)

Buka aplikasi VirtualBox, maka akan muncul tampilan seperti berikut.

![Screenshot 5](images/05.png)

### Install Ubuntu Server

Buka Website Resmi Ubuntu Server (https://ubuntu.com/download/server).

![Screenshot 6](images/06.png)

Klik Download untuk mengunduh file ISO Ubuntu Server versi terbaru. Maka file ISO tersebut akan terdownload dan tunggu hingga proses download selesai

![Screenshot 7](images/07.png)

### Membuat Virtual Machine

Spesifikasi VM yang akan dibuat adalah sebagai berikut:

| Komponen | Spesifikasi |
|---|---|
| Name | Ubuntu Server |
| Type | Linux |
| RAM | 1,5 GB |
| Storage | 25 GB |
| Processor | 1 Core |
| OS | Ubuntu Server |

Langkah:

Pada VirtualBox, Klik New

![Screenshot 8](images/08.png)

Setelah Klik New, akan muncul form berikut

![Screenshot 9](images/09.png)

Pada VM Name, isi name sesuai dengan spesifikasi yang telah dicantumkan

![Screenshot 10](images/10.png)

Pada VM Folder, pilih folder sesuai dengan pilihan kita. Pada Project ini saya menggunakan path folder D:\VM VirtualBox

![Screenshot 11](images/11.png)

Pada ISO Image, pilih file iso ubuntu server kita

![Screenshot 12](images/12.png)

Unchecklist “Proceed with Unattended Installation”

![Screenshot 13](images/13.png)

Selanjutnya kita akan mengatur spesifikasi RAM & CPU kita. Klik bagian “Specify virtual hardware”.

Base Memory, kita akan atur menjadi 1536 MB atau 1,5GB

![Screenshot 14](images/14.png)

CPU, kita akan atur menjadi 1 core

![Screenshot 15](images/15.png)

Selanjutnya kita akan mengatur spesifikasi Storage kita. Klik bagian “Specify virtual hard disk”.

Pada bagian Hard Disk File Location and Size, pastikan path file location sudah sesuai dengan folder VM kita dan untuk Disk Size sesuaikan dengan spesifikasi kita.

![Screenshot 16](images/16.png)

Setelah itu, kita klik finish

![Screenshot 17](images/17.png)

Maka Kita telah berhasil membuat VM

![Screenshot 18](images/18.png)

### Konfigurasi Ubuntu Server

Klik tombol Start untuk menyalakan VM kita

![Screenshot 19](images/19.png)

Saat mesin virtual dinyalakan dan file ISO terdeteksi, menu boot GNU GRUB akan muncul. Pilih opsi “Try or Install Ubuntu Server” dan tekan Enter untuk memulai proses.

![Screenshot 20](images/20.png)

Pilih bahasa yang akan digunakan selama instalasi sistem operasi. Saya memilih English sebagai bahasa default sistem operasi. Lalu tekan Enter untuk melanjutkan ke menu berikutnya.

![Screenshot 21](images/21.png)

Tentukan tata letak (layout) dan varian papan ketik yang digunakan, secara umum menggunakan English (US). Pilih tombol selesai atau Done untuk lanjut.

![Screenshot 22](images/22.png)

Pilih jenis instalasi dasar, yaitu Ubuntu Server . Pastikan opsi terpilih dengan benar, lalu lanjutkan.

![Screenshot 23](images/23.png)

Periksa antarmuka jaringan (network interface) yang tersedia—dalam hal ini terdeteksi adapter enp0s3 dengan konfigurasi DHCP (10.0.2.15/24) dari VirtualBox. Lanjutkan jika konfigurasi sudah sesuai.

![Screenshot 24](images/24.png)

Masukkan alamat mirror repositori Ubuntu dengan http://id.archive.ubuntu.com/ubuntu/. Sistem akan secara otomatis menguji lokasi mirror tersebut.

![Screenshot 25](images/25.png)

Setelah pengujian selesai dan status menunjukkan "This mirror location passed tests", sistem akan memuat daftar paket (Reading package lists...).

![Screenshot 26](images/26.png)

Pilih metode partisi penyimpanan. Pilih opsi Use an entire disk pada virtual disk 25 GB (VBOX_HARDDISK…) dan centang “Set up this disk as an LVM group” untuk manajemen partisi yang lebih fleksibel.

![Screenshot 27](images/27.png)

Tinjau ringkasan partisi yang akan dibuat oleh sistem, termasuk direktori root (/) pada logical volume dan direktori boot (/boot) pada partisi lokal. Jika sudah sesuai, pilih lanjutkan.

![Screenshot 28](images/28.png)

Pesan peringatan terakhir akan muncul bahwa instalasi akan memformat disk yang dipilih dan menghapus data yang ada. Pilih opsi [ Continue ] dan tekan Enter untuk memulai proses instalasi secara permanen.

![Screenshot 29](images/29.png)

Masukkan informasi identitas sistem, seperti nama lengkap (Your name), nama server (Your servers name), nama pengguna (Pick a username), serta kata sandi (Choose a password dan Confirm your password) untuk akses login dan hak akses sudo.

![Screenshot 30](images/30.png)

Pilih opsi Skip for now untuk melewatkan peningkatan ke Ubuntu Pro, lalu lanjutkan.

![Screenshot 31](images/31.png)

Centang opsi Install OpenSSH server dan Allow password authentication over SSH agar mesin virtual dapat diakses dari luar secara aman melalui protokol SSH, lalu lanjutkan.

![Screenshot 32](images/32.png)

Sistem akan menjalankan proses instalasi otomatis, hingga pemasangan paket OpenSSH dan pembaruan keamanan.

![Screenshot 33](images/33.png)

Setelah proses instalasi selesai, pilih opsi [Reboot Now] untuk memulai ulang mesin virtual.

![Screenshot 34](images/34.png)

Jika diminta pesan “Please remove the installation medium”, then press ENTER, tekan Enter.

![Screenshot 35](images/35.png)

Setelah sistem selesai melakukan booting ulang, layar login akan muncul.

Masukkan username dan password yang telah dibuat sebelumnya pada langkah konfigurasi profil.

![Screenshot 36](images/36.png)

Setelah berhasil masuk, ringkasan informasi sistem (System information), status penggunaan sumber daya, serta alamat IP akan ditampilkan bersama prompt terminal siap pakai

![Screenshot 37](images/37.png)

### Update Sistem & Install Paket

Setelah berhasil masuk ke dalam terminal Ubuntu Server, perbarui indeks repositori paket dengan menjalankan perintah berikut:

```bash
sudo apt update
```

Ketik password pengguna saat muncul permintaan autentikasi sudo

![Screenshot 38](images/38.png)

Sistem akan mengunduh informasi paket terbaru dari mirror repositori. Setelah proses selesai, terminal akan menampilkan jumlah paket yang siap untuk ditingkatkan (47 packages can be upgraded).

![Screenshot 39](images/39.png)

Jalankan perintah berikut untuk mengunduh dan memperbarui seluruh paket perangkat lunak ke versi terbaru secara otomatis:

```bash
sudo apt upgrade -y
```

Sistem akan menampilkan daftar paket yang ditingkatkan beserta ringkasan ukuran unduhan dan ruang penyimpanan yang digunakan.

![Screenshot 40](images/40.png)

Untuk memasang paket perangkat lunak yang dibutuhkan—yaitu cURL , net-tools, dan editor teks Vim, jalankan perintah berikut:

```bash
sudo apt install curl net-tools vim -y
```

Gunakan perintah berikut untuk memastikan aplikasi “curl” sudah terpasang dan memeriksa detail versi serta fitur yang didukung:

```bash
curl --version
```

Hasil:

![Screenshot 41](images/41.png)

Tampilkan informasi lengkap antarmuka jaringan, alamat IP (10.0.2.15), subnet mask, dan statistik lalu lintas data menggunakan perintah:

```bash
ifconfig
```

Hasil:

![Screenshot 42](images/42.png)

Periksa daftar fitur kompilasi editor teks Vim serta lokasi file konfigurasi “vim” dengan perintah:

```bash
vim --version
```

Hasil:

![Screenshot 43](images/43.png)

## Part 2 : Pembuatan User, Group & Permission

### Pembuatan User & Group

Langkah awal adalah membuat 3 akun pengguna baru di sistem beserta pembuatan direktori home otomatis

**User 1**

```bash
sudo useradd -m user1
```

Hasil:

![Screenshot 44](images/44.png)

**User 2 & User 3**

```bash
sudo useradd -m user2
sudo useradd -m user3
```

Hasil:

![Screenshot 45](images/45.png)

Setelah akun berhasil dibuat, tentukan kata sandi untuk masing-masing user agar bisa digunakan untuk proses login atau berpindah sesi.

**User 1**

```bash
sudo passwd user1
```

Hasil:

![Screenshot 46](images/46.png)

**User 2**

```bash
sudo passwd user2
```

Hasil:

![Screenshot 47](images/47.png)

**User 3**

```bash
sudo passwd user3
```

Hasil:

![Screenshot 48](images/48.png)

Buat dua kelompok (group) baru yang nantinya akan menaungi masing-masing pembagian tugas

```bash
sudo groupadd dev
sudo groupadd ops
```

Hasil:

![Screenshot 49](images/49.png)

Masukkan user 1 dan user 2 ke dalam group dev

```bash
sudo usermod -aG dev user1
sudo usermod -aG dev user2
```

Hasil:

![Screenshot 50](images/50.png)

Masukkan user 3 ke dalam group ops

```bash
sudo usermod -aG ops user3
```

Hasil:

![Screenshot 51](images/51.png)

Buat direktori /project/dev dan /project/ops  menggunakan perintah mkdir dengan opsi -p untuk membuat direktori

```bash
sudo mkdir -p /project/dev
sudo mkdir -p /project/ops
```

Hasil:

![Screenshot 52](images/52.png)

### Manajemen Permission

Ubah group pemilik dari masing-masing direktori agar sesuai dengan peruntukannya group dev untuk direktori development dan group ops untuk direktori operations

```bash
sudo chown :dev /project/dev
sudo chown :ops /project/ops
```

Hasil:

![Screenshot 53](images/53.png)

Berikan hak akses 770 (pemilik dan anggota group memiliki akses penuh baca, tulis, dan eksekusi; sementara pengguna lain tidak memiliki akses sama sekali) pada kedua direktori tersebut:

```bash
sudo chmod 770 /project/dev
sudo chmod 770 /project/ops
```

Hasil:

![Screenshot 54](images/54.png)

### Pengujian

Masuk sebagai user 1 (anggota group dev ), lalu coba buat file di dalam direktori /project/dev.

```bash
su - user1
touch /project/dev/test-dev.txt
exit
```

Hasil:

![Screenshot 55](images/55.png)

Masuk kembali sebagai user3 (anggota group ops ), lalu coba buat file di dalam direktori /project/ops .

```bash
su - user3
touch /project/ops/test-ops.txt
exit
```

Hasil:

![Screenshot 56](images/56.png)

Masuk sebagai user3 (yang merupakan anggota group ops dan bukan anggota group dev ), lalu coba buat file atau lihat isi direktori /project/dev .

```bash
su - user3
touch /project/dev/test-fail.txt
ls /project/dev
exit
```

Hasil:

![Screenshot 57](images/57.png)

Masuk sebagai user1 (yang merupakan anggota group dev dan bukan anggota group ops ), lalu coba buat file atau lihat isi direktori /project/ops .

```bash
su - user1
ls /project/ops
exit
```

Hasil:

![Screenshot 58](images/58.png)

## Part 3 : Instalasi & Konfigurasi Nginx

Lakukan pembaruan daftar paket pada sistem Ubuntu Server dengan perintah:

```bash
sudo apt update
```

Hasil:

![Screenshot 59](images/59.png)

Jalankan perintah untuk menginstal paket Nginx:

```bash
sudo apt install nginx -y
```

Hasil:

![Screenshot 60](images/60.png)

Jalankan layanan Nginx agar aktif dan berjalan secara otomatis setiap kali server dinyalakan:

Menyalakan Nginx

```bash
sudo systemctl start nginx
```

Hasil:

![Screenshot 61](images/61.png)

Mengaktifkan Nginx

```bash
sudo systemctl enable nginx
```

Hasil:

![Screenshot 62](images/62.png)

Periksa status layanan Nginx untuk memastikan web server berjalan normal (active (running)):

```bash
sudo systemctl status nginx
```

Hasil:

![Screenshot 63](images/63.png)

Pindahkan posisi direktori kerja terminal ke folder penyimpanan file web default Nginx:

```bash
cd /var/www/html
```

Hasil:

![Screenshot 64](images/64.png)

Buka atau buat file index.html  menggunakan teks editor nano

```bash
sudo nano index.html
```

Masukkan kode HTML sederhana berikut ke dalam editor:

```html
<!DOCTYPE html>
<html>
<head>
    <title>Website Pertama Saya</title>
</head>
<body>
    <h1>Hello, ini website pertama saya!</h1>
    <p>oleh : Muhammad</p>
</body>
</html>
```

Hasil:

![Screenshot 65](images/65.png)

![Screenshot 66](images/66.png)

Simpan perubahan dengan menekan tombol Ctrl + O , lalu Enter , dan keluar dari editor dengan menekan Ctrl + X .

Hasil:

![Screenshot 67](images/67.png)

Cari tahu alamat IP mesin virtual untuk keperluan pengujian akses melalui browser dengan perintah:

```bash
hostname -I
```

Hasil:

![Screenshot 68](images/68.png)

Buka web browser di komputer utama (host), lalu ketikkan alamat IP VM pada bilah alamat:

```text
http://192.168.100.41
```

Hasil:

![Screenshot 69](images/69.png)
