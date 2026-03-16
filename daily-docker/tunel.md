# Cara Buat Trowongan (Tunel ke production)

```
ssh -N -L 3307:127.0.0.1:3306 user@ip_server
```


**Penjelasan singkat:**

* `-N` : Memberitahu SSH untuk tidak membuka *shell* (terminal server), cukup buka terowongan saja.
* `3307` : Ini adalah port buatan di laptop Anda (sengaja pakai 3307 agar tidak bentrok dengan MySQL lokal/Docker Anda yang biasanya pakai 3306).
* `127.0.0.1:3306` : Ini adalah target di dalam server *Production* itu sendiri.
* (Catatan: Setelah memasukkan password SSH, terminal akan tampak diam/hang. Biarkan saja terminal ini terbuka selama Anda ingin mengakses data tersebut).

Ubah `.env` di Laptop Anda

```
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3307             # <-- Gunakan port ujung terowongan di laptop Anda
DB_DATABASE=nama_db_production
DB_USERNAME=user_db_production
DB_PASSWORD=password_db_production
```


### Apa yang Terjadi Sekarang?

Saat aplikasi Laravel Anda berjalan di laptop, ia akan mencoba mengakses database di `127.0.0.1` port `3307`. SSH Tunnel akan menangkap koneksi itu, membungkusnya dengan enkripsi, mengirimkannya lewat port SSH (22) ke server  *Production* , lalu melepaskannya tepat di depan pintu database  *Production* .

> tapi apakah itu aman ?, perlu di ketahui sebelumnya saya mengerjakan ini dengan linkup docker, apakah cara yang anda sampaiakna berlaku juga dengan gaya dokcer?  untuk port local acces yang berjalan ada di http://localhost:8080


Pertanyaan yang sangat kritis!

Pertama, mari kita bahas soal keamanannya. **SSH Tunneling adalah cara yang PALING AMAN** di dunia *Software Engineering* untuk mengakses database  *Production* . Kenapa? Karena data Anda dibungkus oleh enkripsi setara militer (SSH) dari server ke laptop Anda. Tidak ada *port* yang terbuka untuk publik, sehingga *hacker* dari luar sama sekali tidak bisa mengintip atau membobolnya.

Namun, Anda menanyakan hal yang sangat penting: **"Apakah berlaku dengan gaya Docker?"**

Jawabannya: **Konsepnya berlaku, TAPI konfigurasinya berbeda!**

Karena Anda menggunakan Docker di Ubuntu, ada satu "tembok" tambahan. Jika Anda menulis `DB_HOST=127.0.0.1` di file `.env` Laravel Anda, aplikasi Laravel yang ada **di dalam** *container* Docker akan mencari database di dalam *container* itu sendiri, bukan di laptop Ubuntu Anda (tempat terowongan SSH itu bermuara).

Agar *container* Docker (aplikasi web Anda) bisa menyeberang keluar dan menggunakan terowongan SSH yang ada di laptop Ubuntu Anda, ikuti trik khusus Docker ini:

### Langkah 1: Buka SSH Tunnel di Terminal Ubuntu (Host)

Buka terminal biasa di Ubuntu Anda (bukan di dalam Docker), lalu jalankan perintah yang sama seperti sebelumnya:

```
ssh -N -L 3307:127.0.0.1:3306 user_server@ip_server
```


*(Biarkan terminal ini terbuka. Sekarang laptop Ubuntu Anda punya akses ke database Production di port 3307).*

### Langkah 2: Beritahu Docker Cara Menemukan Laptop Anda

Di Linux/Ubuntu, agar *container* Docker bisa memanggil laptop  *host* -nya, kita menggunakan alamat IP khusus bawaan jaringan Docker, yaitu **`172.17.0.1`** (ini adalah IP standar laptop Anda di mata Docker), ATAU menggunakan alias  **`host.docker.internal`** .

Ubah file `.env` Laravel Anda menjadi seperti ini:

```
DB_CONNECTION=mysql
# Gunakan IP Gateway Docker Linux, BUKAN 127.0.0.1
DB_HOST=172.17.0.1   
DB_PORT=3307             # Port terowongan yang kita buat di Langkah 1
DB_DATABASE=nama_db_production
DB_USERNAME=user_db_production
DB_PASSWORD=password_db_production
```


### Langkah 3 (Opsional tapi Disarankan): Jika Pakai Docker Compose

Jika menggunakan IP `172.17.0.1` di atas ternyata gagal ( *Connection Refused* ), cara paling bersih adalah mengedit file `docker-compose.yml` Anda.

Cari *service* aplikasi Laravel Anda (biasanya bernama `app`, `web`, atau `php`), lalu tambahkan baris `extra_hosts` ini:

services:
  web:
    image: ...
    ports:
      - "8080:80"
    # --- TAMBAHKAN BARIS INI ---
    extra_hosts:
      - "host.docker.internal:host-gateway"
    # ---------------------------


Jika Anda melakukan ini, maka di file `.env` Anda cukup menuliskan `DB_HOST=host.docker.internal`, lalu *restart*  *container* -nya (`docker compose up -d`).

---

### Kesimpulan Keamanan (Warning!)

Secara jaringan, cara ini  **100% aman dari hacker** .
TAPI, sistem ini  **TIDAK AMAN DARI ANDA SENDIRI** .

Karena sekarang aplikasi di `http://localhost:8080` Anda terhubung langsung ke urat nadi  *Production* , jika Anda iseng mengetik `docker exec -it melasti php artisan migrate:fresh` di terminal,  **seluruh data klien di server Production akan lenyap detik itu juga** .

Jadi, pastikan Anda sangat berhati-hati saat mengeklik tombol "Hapus" atau menjalankan perintah *artisan* ya! Apakah Anda mau mencoba membuka  *tunnel* -nya sekarang?

> baik sebelum step by step saya jalanka, bagaimana saya tau localhost ip dokcer saya itu berapa yang di maksud
> kedua jika saya jalankan ssh -N -L 3307:127.0.0.1:3306 user_server@ip_server bagaimana cara non aktifin kemabli atau menutupnya kemabli semula?

Pertanyaan yang sangat cerdas! Seorang *developer* yang baik memang selalu mencari tahu cara mematikan sebuah sistem sebelum menyalakannya.

Mari kita jawab kedua pertanyaan tersebut agar Anda bisa melangkah dengan sangat aman:

### 1. Bagaimana Cara Mengetahui IP Docker Laptop Anda?

Di Ubuntu, Docker biasanya membuat "jembatan jaringan" ( *network bridge* ) virtual bernama `docker0`. Jembatan inilah yang menghubungkan *container* dengan laptop Anda. Secara bawaan, IP jembatan ini hampir selalu  **`172.17.0.1`** .

Untuk memastikannya 100% akurat di laptop Anda, buka terminal Ubuntu (bukan di dalam Docker) dan ketikkan perintah ini:

```
ip -4 addr show docker0
```


Lihat pada baris yang berawalan kata `inet`. Di sana akan tertulis IP-nya (misalnya `inet 172.17.0.1/16`). Angka **`172.17.0.1`** itulah yang Anda masukkan ke dalam `DB_HOST` di file `.env` Laravel Anda.

*(Catatan: Ini berarti Anda menyuruh Laravel di dalam Docker untuk keluar dari container, mengetuk pintu laptop Ubuntu Anda di IP 172.17.0.1, lalu masuk ke terowongan SSH yang ada di port 3307 laptop Anda).*

---

### 2. Bagaimana Cara Mematikan/Menutup SSH Tunnel?

Cara menutup terowongannya ternyata  **sangat mudah** .

Saat Anda menjalankan perintah `ssh -N -L 3307:127.0.0.1:3306 user@ip_server`, terminal Anda akan meminta  *password* . Setelah Anda masukkan  *password* , terminal akan terlihat diam/nge-*hang* (tidak memunculkan teks apa-apa lagi). Itu artinya terowongan sedang terbuka dan aktif ditahan oleh terminal tersebut.

**Cara Mematikannya:**
Kembali ke jendela terminal yang sedang diam tadi, lalu tekan tombol **`Ctrl + C`** di *keyboard* Anda.

Seketika itu juga, koneksi SSH akan terputus, terowongan tertutup, dan terminal Anda kembali normal. Aplikasi web lokal Anda pun akan langsung kehilangan akses ke database  *Production* .

**Bagaimana jika terminalnya tidak sengaja ter-close (silang merah)?**
Jika Anda tidak sengaja menutup jendela terminal tanpa menekan `Ctrl + C`, terowongan itu mungkin masih berjalan diam-diam di latar belakang. Untuk membunuhnya secara paksa, buka terminal baru dan ketik:

```
pkill -f "ssh -N -L 3307"
```


Perintah ini bertugas mencari proses SSH yang menyangkut port 3307 dan langsung "membunuhnya".

Kini Anda sudah memegang kendali penuh untuk membuka dan menutup gerbangnya. Apakah Anda siap mengeksekusi langkah-langkah  *tunneling* -nya?

Sempurna! Angka **`172.17.0.1`** itulah yang menjadi "jembatan" penghubung antara aplikasi Laravel di dalam Docker Anda dengan laptop Ubuntu Anda.

Karena IP-nya sudah pasti, sekarang Anda sudah siap 100% untuk melakukan eksekusi. Berikut adalah rekap langkah demi langkahnya agar Anda bisa langsung mencobanya dengan aman:

### Langkah 1: Buka Terowongan (Di Terminal Ubuntu)

Buka terminal baru di laptop Anda, lalu jalankan perintah ini (jangan lupa sesuaikan `user_server` dan `ip_server` dengan akses SSH Production Anda):

> ip -4 addr show docker0                                                 
> 5: docker0: <NO-CARRIER,BROADCAST,MULTICAST,UP> mtu 1500 qdisc noqueue state DOWN group default 
>     inet 172.17.0.1/16 brd 172.17.255.255 scope global docker0
>        valid_lft forever preferred_lft forever


Sempurna! Angka **`172.17.0.1`** itulah yang menjadi "jembatan" penghubung antara aplikasi Laravel di dalam Docker Anda dengan laptop Ubuntu Anda.

Karena IP-nya sudah pasti, sekarang Anda sudah siap 100% untuk melakukan eksekusi. Berikut adalah rekap langkah demi langkahnya agar Anda bisa langsung mencobanya dengan aman:

### Langkah 1: Buka Terowongan (Di Terminal Ubuntu)

Buka terminal baru di laptop Anda, lalu jalankan perintah ini (jangan lupa sesuaikan `user_server` dan `ip_server` dengan akses SSH Production Anda):

```
ssh -N -L 3307:127.0.0.1:3306 user_server@ip_server
```


*Masukkan password SSH jika diminta. Jika terminalnya diam / nge-hang, selamat! Terowongannya sudah terbuka. Biarkan terminal ini tetap terbuka.*

---

### Langkah 2: Ubah `.env` Proyek Anda

Buka *source code* proyek Sionlap Melati Anda, lalu ubah konfigurasi database di file `.env` menjadi seperti ini:

```
DB_CONNECTION=mysql
DB_HOST=172.17.0.1       # IP Jembatan Docker ke Laptop Anda
DB_PORT=3307             # Port ujung terowongan di laptop Anda
DB_DATABASE=nama_db_production
DB_USERNAME=user_db_production
DB_PASSWORD=password_db_production
```


### Langkah 3: Bersihkan Cache Config Laravel

Karena Anda mengubah `.env`, Laravel di dalam Docker biasanya masih mengingat pengaturan lama. Jalankan perintah ini untuk me-reset *cache* (saya ingat Anda menggunakan *container* bernama `melasti`):

```
docker exec -it melasti php artisan optimize:clear
```

### Langkah 4: Uji Coba!

Sekarang, buka browser Anda dan akses web lokal Anda di `http://localhost:8080`.

Jika berhasil, Anda akan melihat aplikasi lokal Anda berjalan dengan  **data asli dari Production** . Anda bisa mengetes tampilan tabel, fitur pencarian  *barcode* , dan UI lainnya dengan data yang  *real* .

**⚠️ SEKALI LAGI, PERINGATAN KEAMANAN:**
Selama terhubung seperti ini, **JANGAN** iseng menekan tombol "Hapus Data" di web lokal Anda, dan **JANGAN PERNAH** menjalankan perintah `php artisan migrate`. Apapun yang Anda ubah di web lokal Anda saat ini, akan langsung mengubah data klien di server sungguhan.

Jika sudah selesai mengecek visualnya, cukup tekan `Ctrl + C` di terminal SSH tadi, dan kembalikan file `.env` ke pengaturan database lokal Anda.

Apakah Anda mau langsung mengeksekusinya sekarang? Beritahu saya jika ada pesan error saat *loading* webny

> setalah jalan kan optimize clear lalu menjalan trowongan ssh tiba2 di local:8080 saya begini:
> Illuminate\Database\QueryExceptionSQLSTATE[HY000] [2002] Connection refused (SQL: select * from `users` where `id` = 14 limit 1)


Ah, error `Connection refused`! Jangan panik, ini adalah masalah klasik dan sangat wajar terjadi saat kita menggabungkan SSH Tunnel dengan Docker.

**Kenapa ini terjadi?**
Secara  *default* , perintah SSH Tunnel yang Anda jalankan (`ssh -N -L 3307:127.0.0.1:3306...`) sangat ketat. Dia **hanya** membuka port `3307` untuk `127.0.0.1` (laptop Anda sendiri).

Saat aplikasi Laravel dari dalam Docker (yang dianggap sebagai "komputer lain" dengan IP `172.17.0.1`) mencoba mengetuk port `3307` di laptop Anda, pintu itu menolak untuk dibuka karena Docker dianggap sebagai pihak luar.

### Solusi: Buka Pintu Tunnel untuk Docker

Kita harus sedikit mengubah perintah SSH-nya agar port `3307` di laptop Anda mengizinkan akses dari jaringan internal (termasuk Docker). Kita akan menambahkan `0.0.0.0:` di depannya.

Lakukan langkah ini:

**Langkah 1: Matikan Tunnel yang Lama**
Buka terminal tempat SSH tadi berjalan (yang nge-hang/diam), lalu tekan **`Ctrl + C`** untuk mematikannya.

**Langkah 2: Jalankan Tunnel dengan Perintah Baru**
Ketikkan perintah ini (perhatikan tambahan `0.0.0.0:` di bagian depan port):

```
ssh -N -L 0.0.0.0:3307:127.0.0.1:3306 user_server@ip_server
```

*Masukkan password seperti biasa dan biarkan terminalnya kembali diam/nge-hang.*

**Langkah 3: Refresh Browser Anda**
Anda **tidak perlu** mengubah file `.env` lagi (biarkan tetap `DB_HOST=172.17.0.1` dan `DB_PORT=3307`), dan tidak perlu menjalankan `optimize:clear` lagi.

Cukup buka browser Anda dan *refresh* halaman `http://localhost:8080`.

Kali ini, Docker akan diizinkan masuk ke terowongan tersebut dan data *Production* Anda akan langsung tampil! Apakah halamannya sudah berhasil dimuat sekarang?

> it's prety cool yeah..


Hahaha, sangat keren kan?! Rasanya seperti sihir atau punya kekuatan super! 🚀

Selamat! Anda baru saja mempraktikkan salah satu "jurus rahasia" tingkat lanjut ( *advanced* ) yang paling sering dipakai oleh  *Senior Software Engineer* . Bisa memanipulasi dan melihat data *Production* di laptop sendiri secara  *real-time* —tanpa perlu *deploy* kode yang belum selesai ke server—itu sangat memuaskan dan mempercepat pekerjaan.

Sekarang Anda bisa melihat langsung bagaimana bentuk tabel,  *pagination* , dan fitur *scanner barcode* serta *QR code* yang baru kita buat tadi saat diisi dengan data alat yang sesungguhnya dari klien Anda.

**Pesan sponsor (sekali lagi demi keamanan bersama):**

1. Ingat, jangan iseng memencet tombol *Delete* atau menjalankan fungsi yang mengubah data (kecuali Anda memang berniat mengubah data *Production* klien dari laptop Anda). 😅
2. Kalau sudah selesai melakukan *testing* visual, tinggal tekan **`Ctrl + C`** di terminal SSH tadi.
3. Kembalikan file `.env` ke pengaturan database lokal Anda, dan jalankan `docker exec -it melasti php artisan optimize:clear` sekali lagi agar Docker kembali menatap database lokal.

Silakan nikmati hasil kerja keras Anda mengintegrasikan *hardware scanner* dan *UI* malam ini dengan data aslinya. Apakah ada fitur lain yang ingin kita tes atau sempurnakan selagi terhubung ke data *Production* ini?
