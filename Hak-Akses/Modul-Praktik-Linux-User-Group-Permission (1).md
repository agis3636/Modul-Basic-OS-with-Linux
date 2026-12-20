# MODUL PRAKTIK LINUX
## USER, GROUP, OWNERSHIP & PERMISSION

**OS:** Ubuntu Desktop / Ubuntu Server  
**Level:** Basic – Advanced  
**Tujuan:** Memahami akun Linux, group, kepemilikan file/folder, permission `rwx`, dan pengujian hak akses antar-user.

## Tujuan Pembelajaran

Setelah praktik, mahasiswa mampu:

1. Memahami user `root` dan user biasa.
2. Membuat, mengubah, dan menghapus user.
3. Membuat group dan memasukkan user ke group.
4. Memahami Owner, Group, dan Others.
5. Mengatur permission dengan `chmod`.
6. Mengatur kepemilikan dengan `chown` dan `chgrp`.
7. Menguji hak akses Read, Write, dan Execute menggunakan beberapa user.
8. Memahami permission file dan direktori.
9. Mengenal SGID, SUID, Sticky Bit, ACL, dan `umask`.

> **Persiapan:** Gunakan VM atau komputer Linux milik sendiri. Jalankan praktik dengan akun yang memiliki hak `sudo`. Semua file latihan dibuat di `/srv/permission-lab`, bukan di direktori sistem penting.

---

# BAGIAN 1 — DASAR USER LINUX

## 1.1 Melihat user yang sedang digunakan

```bash
whoami
```

Fungsi: menampilkan username yang sedang login.

```bash
id
```

Fungsi: menampilkan UID, GID, dan seluruh group user.

```bash
groups
```

Fungsi: menampilkan group yang diikuti user saat ini.

```bash
id agis
```

Fungsi: melihat identitas user tertentu. Ganti `agis` dengan username yang tersedia.

| Syntax | Fungsi |
|---|---|
| `whoami` | Menampilkan username aktif |
| `id` | Menampilkan UID dan GID |
| `groups` | Menampilkan keanggotaan group |

## 1.2 Root dan user biasa

- `root` adalah akun administrator dengan hak akses penuh.
- User biasa digunakan untuk aktivitas harian dan memiliki hak akses terbatas.
- `sudo` menjalankan satu perintah dengan hak administrator sesuai izin user.

```bash
sudo apt update
```

`sudo` menjalankan `apt update` dengan hak administrator.

Masuk ke shell root:

```bash
sudo -i
```

Keluar dari shell root:

```bash
exit
```

Periksa user aktif:

```bash
whoami
```

## 1.3 Melihat daftar user dan group

```bash
getent passwd
```

Menampilkan database akun user yang dikenali sistem.

```bash
getent passwd andi
```

Menampilkan informasi user `andi` saja.

```bash
getent group
```

Menampilkan daftar group.

```bash
getent group multimedia
```

Menampilkan informasi group `multimedia`.

File penting:

| File | Isi |
|---|---|
| `/etc/passwd` | Informasi akun user |
| `/etc/group` | Informasi group |
| `/etc/shadow` | Informasi hash password dan masa berlaku password; hanya dapat dibaca oleh pihak berwenang |

---

# BAGIAN 2 — MEMBUAT DAN MENGELOLA USER

## 2.1 Membuat user dengan `adduser`

```bash
sudo adduser andi
```

Membuat user `andi`. Ubuntu akan meminta password dan informasi tambahan.

Periksa hasilnya:

```bash
id andi
ls -lah /home/andi
```

`/home/andi` adalah direktori pribadi user `andi`.

## 2.2 Membuat user dengan `useradd`

```bash
sudo useradd -m -U -s /bin/bash budi
sudo passwd budi
```

| Syntax | Fungsi |
|---|---|
| `useradd` | Membuat user |
| `-m` | Membuat home directory |
| `-U` | Membuat group dengan nama yang sama |
| `-s /bin/bash` | Menentukan shell login Bash |
| `passwd budi` | Mengatur password user Budi |

**Perbedaan:** `adduser` lebih interaktif; `useradd` menyediakan opsi konfigurasi yang lebih eksplisit.

## 2.3 Mengubah dan mengunci password

```bash
sudo passwd andi
```

Mengganti password user `andi`.

```bash
sudo passwd -l andi
```

Mengunci autentikasi password user `andi`.

```bash
sudo passwd -u andi
```

Membuka kunci password user `andi`.

```bash
sudo passwd -S andi
```

Melihat status password user.

> Mengunci password tidak otomatis menonaktifkan semua cara login. Contohnya, autentikasi SSH menggunakan public key mungkin tetap dapat digunakan.

## 2.4 Menghapus user

```bash
sudo deluser budi
```

Menghapus akun `budi`, tetapi tidak otomatis menghapus home directory-nya.

```bash
sudo deluser --remove-home budi
```

Menghapus akun sekaligus home directory dan mail spool terkait. Pastikan data sudah dicadangkan.

---

# BAGIAN 3 — GROUP DAN SIMULASI DIVISI

## 3.1 Skenario praktikum

Simulasi perusahaan memiliki dua divisi dan empat user:

| User | Divisi | Group |
|---|---|---|
| `andi` | Multimedia | `multimedia` |
| `budi` | Multimedia | `multimedia` |
| `cici` | Programmer | `programmer` |
| `dodi` | Programmer | `programmer` |

Pengujian dilakukan berdasarkan divisi. Anggota Multimedia menguji akses ke folder Multimedia, sedangkan anggota Programmer menguji akses ke folder Programmer. User dari divisi lain digunakan untuk membuktikan bahwa akses ditolak.

## 3.2 Membuat group

```bash
sudo groupadd multimedia
sudo groupadd programmer
```

`groupadd` membuat group baru.

## 3.3 Membuat empat user

```bash
sudo adduser andi
sudo adduser budi
sudo adduser cici
sudo adduser dodi
```

Ikuti prompt untuk membuat password masing-masing user.

## 3.4 Memasukkan user ke group

```bash
sudo usermod -aG multimedia andi
sudo usermod -aG multimedia budi
sudo usermod -aG programmer cici
sudo usermod -aG programmer dodi
```

| Syntax | Fungsi |
|---|---|
| `usermod` | Mengubah konfigurasi user |
| `-a` | Append: menambahkan keanggotaan tanpa mengganti daftar group lain |
| `-G` | Menentukan supplementary group |
| `multimedia` | Nama group tujuan |
| `andi` | User yang ditambahkan |

> Jangan menggunakan `usermod -G` tanpa `-a` jika hanya ingin menambahkan group. Tanpa `-a`, daftar supplementary group sebelumnya dapat tergantikan.

## 3.5 Verifikasi user dan group

```bash
id andi
id budi
id cici
id dodi
```

```bash
getent group multimedia
getent group programmer
```

Contoh hasil:

```text
multimedia:x:1002:andi,budi
programmer:x:1003:cici,dodi
```

Nomor GID bisa berbeda pada setiap komputer.

Berpindah menjadi user lain:

```bash
sudo -iu andi
whoami
exit
```

- `sudo -iu andi`: membuka login shell sebagai Andi.
- `whoami`: memastikan user aktif.
- `exit`: keluar dari sesi user tersebut.

> Setelah group user diubah, sesi desktop/terminal yang sudah terbuka mungkin belum membaca keanggotaan terbaru. Logout lalu login kembali untuk memperbarui sesi.

---

# BAGIAN 4 — MEMAHAMI PERMISSION `rwx`

Linux membagi permission menjadi tiga kelas:

| Kelas | Simbol | Arti |
|---|---|---|
| Owner | `u` | Pemilik file/folder |
| Group | `g` | Group pemilik file/folder |
| Others | `o` | User lain yang bukan Owner dan bukan anggota group pemilik |

Jenis permission:

| Permission | Nilai | Pada file | Pada direktori |
|---|---:|---|---|
| Read (`r`) | 4 | Membaca isi file | Melihat daftar nama isi direktori |
| Write (`w`) | 2 | Mengubah isi file | Membuat, menghapus, atau mengganti nama isi direktori jika juga memiliki `x` |
| Execute (`x`) | 1 | Menjalankan file executable | Masuk/melewati direktori (traverse) |

## 4.1 Melihat permission

```bash
touch latihan.txt
ls -l latihan.txt
```

Contoh:

```text
-rw-r--r-- 1 agis agis 0 Nov 22 latihan.txt
```

Pembacaan:

```text
-rw-r--r--
│ └┬┘└┬┘└┬┘
│  u   g   o
└ jenis file
```

- Karakter pertama `-` = file biasa.
- `d` = direktori.
- `rw-` = Owner dapat membaca dan menulis.
- `r--` = Group hanya dapat membaca.
- `r--` = Others hanya dapat membaca.

## 4.2 Permission angka (octal)

Nilai dasar:

```text
r = 4
w = 2
x = 1
```

| Angka | Permission |
|---:|---|
| 7 | `rwx` |
| 6 | `rw-` |
| 5 | `r-x` |
| 4 | `r--` |
| 3 | `-wx` |
| 2 | `-w-` |
| 1 | `--x` |
| 0 | `---` |

Contoh:

```bash
chmod 755 latihan.txt
```

Artinya Owner `rwx`, Group `r-x`, Others `r-x`.

```bash
chmod 644 latihan.txt
```

Artinya Owner `rw-`, Group `r--`, Others `r--`.

```bash
chmod 600 latihan.txt
```

Hanya Owner yang dapat membaca dan menulis.

```bash
chmod 700 folder-private
```

Hanya Owner yang memiliki akses penuh ke direktori tersebut.

## 4.3 Permission simbolik

| Simbol | Fungsi |
|---|---|
| `u` | Owner |
| `g` | Group |
| `o` | Others |
| `a` | Semua kelas |
| `+` | Menambahkan permission |
| `-` | Menghapus permission |
| `=` | Menetapkan permission secara spesifik |

Contoh:

```bash
chmod u+x latihan.txt
chmod g+w latihan.txt
chmod o-r latihan.txt
chmod a-rwx latihan.txt
```

- `u+x`: menambahkan execute untuk Owner.
- `g+w`: menambahkan write untuk Group.
- `o-r`: menghapus read untuk Others.
- `a-rwx`: menghapus read, write, execute untuk semua kelas.

---

# BAGIAN 5 — OWNERSHIP: `chown` DAN `chgrp`

Permission mengatur hak akses; ownership menentukan siapa pemilik file dan group pemiliknya.

## 5.1 Melihat ownership

```bash
ls -l
```

Contoh:

```text
-rw-r--r-- 1 andi multimedia 100 laporan.txt
```

- Owner: `andi`.
- Group: `multimedia`.

## 5.2 Mengubah owner dan group

```bash
sudo chown andi:multimedia laporan.txt
```

| Syntax | Fungsi |
|---|---|
| `chown` | Mengubah ownership |
| `andi` | Owner baru |
| `:` | Pemisah owner dan group |
| `multimedia` | Group baru |
| `laporan.txt` | File target |

Mengubah owner saja:

```bash
sudo chown budi laporan.txt
```

Mengubah group saja:

```bash
sudo chgrp programmer laporan.txt
```

Mengubah ownership secara rekursif:

```bash
sudo chown -R andi:multimedia /srv/permission-lab
```

`-R` (recursive) menerapkan perubahan pada direktori beserta seluruh isinya. Selalu periksa path sebelum menggunakan opsi ini.

---

# BAGIAN 6 — PRAKTIK UTAMA: SIMULASI AKSES DUA DIVISI

## 6.1 Skenario

Perusahaan memiliki dua divisi:

| User | Divisi | Group |
|---|---|---|
| Andi | Multimedia | `multimedia` |
| Budi | Multimedia | `multimedia` |
| Cici | Programmer | `programmer` |
| Dodi | Programmer | `programmer` |

Target praktik:

- Andi dan Budi hanya dapat mengakses folder Multimedia.
- Cici dan Dodi hanya dapat mengakses folder Programmer.
- User dari divisi lain tidak dapat masuk atau membuat file di folder tersebut.

> Pastikan Bagian 3 sudah dikerjakan sehingga keempat user dan kedua group sudah tersedia.

## 6.2 Membuat direktori setiap divisi

```bash
sudo mkdir -p /srv/permission-lab/multimedia-room
sudo mkdir -p /srv/permission-lab/programmer-room
```

`mkdir -p` membuat direktori beserta direktori induk yang belum tersedia.

Buat juga file latihan yang akan digunakan kembali pada praktik ACL:

```bash
sudo touch /srv/permission-lab/data.txt
echo "Ini adalah data pengujian Linux" | sudo tee /srv/permission-lab/data.txt
sudo chown andi:multimedia /srv/permission-lab/data.txt
sudo chmod 660 /srv/permission-lab/data.txt
```

## 6.3 Mengatur Owner dan Group dengan `chown`

```bash
sudo chown root:multimedia /srv/permission-lab/multimedia-room
sudo chown root:programmer /srv/permission-lab/programmer-room
```

Artinya:

- Folder `multimedia-room` dimiliki oleh `root` dan group pemiliknya `multimedia`.
- Folder `programmer-room` dimiliki oleh `root` dan group pemiliknya `programmer`.

Periksa hasilnya:

```bash
ls -ld /srv/permission-lab/*-room
```

## 6.4 Mengatur hak akses dengan `chmod`

```bash
sudo chmod 770 /srv/permission-lab/multimedia-room
sudo chmod 770 /srv/permission-lab/programmer-room
```

Arti permission `770`:

| Kategori | Hak akses | Keterangan |
|---|---|---|
| Owner (`root`) | `rwx` | Akses penuh |
| Group | `rwx` | Anggota group dapat masuk, melihat isi, dan membuat file |
| Others | `---` | Tidak memiliki akses |

Dengan pengaturan ini, anggota group masing-masing divisi dapat mengakses folder divisinya. User dari divisi lain masuk kategori Others sehingga aksesnya ditolak.

## 6.5 Menguji akses sebagai user berbeda

Gunakan `sudo -u` untuk menjalankan perintah sebagai user tertentu. Tidak perlu logout dan login berkali-kali.

**Tes divisi Multimedia:**

```bash
sudo -u andi touch /srv/permission-lab/multimedia-room/andi.txt
sudo -u budi touch /srv/permission-lab/multimedia-room/budi.txt
```

Kedua perintah harus berhasil karena Andi dan Budi anggota group `multimedia`.

Coba akses sebagai user Programmer:

```bash
sudo -u cici touch /srv/permission-lab/multimedia-room/cici.txt
sudo -u dodi touch /srv/permission-lab/multimedia-room/dodi.txt
```

Kedua perintah harus ditolak dengan pesan `Permission denied`.

**Tes divisi Programmer:**

```bash
sudo -u cici touch /srv/permission-lab/programmer-room/cici.txt
sudo -u dodi touch /srv/permission-lab/programmer-room/dodi.txt
```

Kedua perintah harus berhasil karena Cici dan Dodi anggota group `programmer`.

Coba akses sebagai user Multimedia:

```bash
sudo -u andi touch /srv/permission-lab/programmer-room/andi.txt
sudo -u budi touch /srv/permission-lab/programmer-room/budi.txt
```

Kedua perintah harus ditolak dengan pesan `Permission denied`.

## 6.6 Memeriksa hasil praktik

```bash
ls -l /srv/permission-lab/multimedia-room
ls -l /srv/permission-lab/programmer-room
```

Hasil yang diharapkan:

- Folder Multimedia berisi file yang dibuat Andi dan Budi.
- Folder Programmer berisi file yang dibuat Cici dan Dodi.
- Percobaan membuat file oleh user dari divisi lain gagal.

**Kesimpulan praktik:**

1. `usermod -aG` menentukan user menjadi anggota group divisi.
2. `chown` menentukan group pemilik direktori.
3. `chmod` menentukan hak akses Owner, Group, dan Others.
4. `sudo -u` digunakan untuk menguji akses menggunakan user yang berbeda.

# BAGIAN 7 — MEMAHAMI PERMISSION DIREKTORI

Permission direktori memiliki arti berbeda dari permission file:

| Permission | Arti pada direktori |
|---|---|
| `r` | Melihat daftar nama isi direktori |
| `w` | Membuat, menghapus, atau mengganti nama isi direktori; biasanya harus disertai `x` |
| `x` | Masuk atau melewati direktori |

Pada praktik dua divisi sebelumnya, kita menggunakan permission `770`:

```text
rwx rwx ---
Owner Group Others
```

- Owner mendapatkan akses penuh.
- Anggota group pemilik direktori mendapatkan akses penuh.
- Others tidak mendapatkan akses.

Lihat permission direktori:

```bash
ls -ld /srv/permission-lab/multimedia-room
ls -ld /srv/permission-lab/programmer-room
```

Pastikan hasil menunjukkan permission `rwxrwx---` dan group pemilik yang sesuai dengan nama divisinya.

# BAGIAN 8 — ADVANCED: SGID, SUID, DAN STICKY BIT

## 8.1 SGID (Set Group ID)

Pada direktori, SGID membuat file/subdirektori baru mewarisi group direktori induknya.

```bash
sudo mkdir -p /srv/permission-lab/shared
sudo chown root:multimedia /srv/permission-lab/shared
sudo chmod 2770 /srv/permission-lab/shared
```

Arti `2770`:

- `2` = SGID.
- `7` = Owner `rwx`.
- `7` = Group `rwx`.
- `0` = Others `---`.

Uji:

```bash
sudo -u andi touch /srv/permission-lab/shared/andi.txt
ls -l /srv/permission-lab/shared
```

File baru seharusnya memiliki group `multimedia`.

> SGID mewariskan group, bukan otomatis memberikan hak write. Permission file baru tetap dipengaruhi mode pembuatan file, `umask`, dan ACL.

## 8.2 Sticky Bit

Sticky Bit pada direktori bersama membatasi penghapusan/rename: user biasa hanya dapat menghapus atau mengganti nama file miliknya sendiri, kecuali pemilik direktori atau root.

Contoh sistem:

```bash
ls -ld /tmp
```

Biasanya terlihat permission seperti `drwxrwxrwt`; huruf `t` menunjukkan Sticky Bit.

Praktik:

```bash
sudo mkdir -p /srv/permission-lab/drop
sudo chown root:multimedia /srv/permission-lab/drop
sudo chmod 1770 /srv/permission-lab/drop
```

- `1` = Sticky Bit.
- `770` = Owner dan Group mendapat akses penuh; Others tidak mendapat akses.

Buat file milik Andi:

```bash
sudo -u andi touch /srv/permission-lab/drop/andi.txt
```

Coba hapus sebagai Budi:

```bash
sudo -u budi rm /srv/permission-lab/drop/andi.txt
```

Hasil: `Operation not permitted`, karena Budi bukan pemilik file atau direktori dan Sticky Bit aktif.

## 8.3 SUID (Set User ID)

SUID pada executable membuat program berjalan dengan effective UID pemilik file, bukan UID user yang menjalankannya. Contoh sistem:

```bash
ls -l /usr/bin/passwd
```

Pada banyak instalasi Ubuntu akan terlihat `s` di bagian permission Owner, misalnya:

```text
-rwsr-xr-x
```

Program `passwd` memerlukan hak khusus untuk mengubah informasi password sistem.

> Jangan sembarangan memasang SUID pada program atau script karena dapat menimbulkan celah keamanan.

---

# BAGIAN 9 — ADVANCED: ACL (ACCESS CONTROL LIST)

ACL memungkinkan hak akses khusus untuk user/group tertentu di luar tiga kelas dasar Owner, Group, dan Others.

Contoh: Budi anggota group `multimedia` yang memiliki write, tetapi untuk satu file tertentu Budi hanya boleh membaca.

## 9.1 Install ACL

```bash
sudo apt update
sudo apt install acl
```

## 9.2 Siapkan file dan berikan ACL

```bash
sudo chown andi:multimedia /srv/permission-lab/data.txt
sudo chmod 660 /srv/permission-lab/data.txt
sudo setfacl -m u:budi:r-- /srv/permission-lab/data.txt
```

Penjelasan:

| Syntax | Fungsi |
|---|---|
| `setfacl` | Mengatur ACL |
| `-m` | Menambahkan/mengubah aturan |
| `u:budi:r--` | User Budi hanya diberi read |

## 9.3 Melihat dan menguji ACL

```bash
getfacl /srv/permission-lab/data.txt
```

Budi bisa membaca:

```bash
sudo -u budi cat /srv/permission-lab/data.txt
```

Budi tidak bisa menulis:

```bash
sudo -u budi sh -c 'echo "Percobaan" >> /srv/permission-lab/data.txt'
```

Hasil yang diharapkan: `Permission denied`.

Hapus ACL khusus Budi:

```bash
sudo setfacl -x u:budi /srv/permission-lab/data.txt
```

## 9.4 Default ACL folder bersama

```bash
sudo setfacl -d -m g:multimedia:rwx /srv/permission-lab/shared
```

Default ACL diwariskan oleh objek baru di dalam direktori, dengan hak efektif tetap dibatasi mode akses yang diminta aplikasi pembuat file.

Periksa:

```bash
getfacl /srv/permission-lab/shared
```

---

# BAGIAN 10 — ADVANCED: UMASK

`umask` menentukan permission yang dikurangi dari permission dasar ketika user membuat file atau direktori baru.

Cek umask:

```bash
umask
```

Nilai umum: `0022`.

Mode dasar:

- File biasa: `666`.
- Direktori: `777`.

Contoh hasil:

| Umask | Permission file | Permission direktori |
|---|---:|---:|
| `0022` | `644` | `755` |
| `0002` | `664` | `775` |
| `0027` | `640` | `750` |

Praktik sebagai Andi:

```bash
sudo -iu andi
umask 0027
touch file-uji.txt
mkdir folder-uji
ls -l file-uji.txt
ls -ld folder-uji
exit
```

| Syntax | Fungsi |
|---|---|
| `sudo -iu andi` | Membuka login shell sebagai Andi |
| `umask 0027` | Mengatur mask untuk sesi shell tersebut |
| `touch` | Membuat file kosong |
| `mkdir` | Membuat direktori |
| `ls -l` | Melihat permission file |
| `ls -ld` | Melihat informasi direktori itu sendiri |
| `exit` | Keluar dari sesi Andi |

`umask` di atas hanya berlaku untuk sesi shell tersebut. Untuk permanen, konfigurasi harus diletakkan pada file startup shell yang sesuai.

---

# BAGIAN 11 — ADMINISTRASI USER LANJUTAN

| Perintah | Fungsi |
|---|---|
| `id username` | Melihat UID, GID, dan group |
| `getent passwd username` | Melihat informasi user |
| `getent group nama-group` | Melihat informasi group |
| `sudo passwd username` | Mengganti password |
| `sudo passwd -l username` | Mengunci autentikasi password |
| `sudo passwd -u username` | Membuka kunci password |
| `sudo usermod -aG group user` | Menambahkan user ke supplementary group |
| `sudo usermod -s /bin/bash user` | Mengubah login shell |
| `sudo chage -l username` | Melihat masa berlaku password |
| `sudo -l` | Melihat hak sudo user saat ini |

Melihat informasi usia password:

```bash
sudo chage -l andi
```

Mengatur usia maksimum password 90 hari:

```bash
sudo chage -M 90 andi
```

- `chage`: mengelola masa berlaku password.
- `-M`: menentukan maksimum hari sebelum password harus diganti.
- `90`: jumlah hari.
- `andi`: username target.

---

# BAGIAN 12 — PRAKTIK AKHIR: SIMULASI PERUSAHAAN DUA DIVISI

## Skenario

Perusahaan mempunyai dua divisi:

| User | Divisi | Group |
|---|---|---|
| andi | Multimedia | multimedia |
| budi | Multimedia | multimedia |
| cici | Programmer | programmer |
| dodi | Programmer | programmer |

## Tugas praktik

1. Buat group `multimedia` dan `programmer`.
2. Buat user `andi`, `budi`, `cici`, dan `dodi`.
3. Masukkan Andi dan Budi ke group `multimedia`; masukkan Cici dan Dodi ke group `programmer`.
4. Buat direktori `/srv/permission-lab/multimedia-room` dan `/srv/permission-lab/programmer-room`.
5. Gunakan `chown` untuk mengatur Owner `root` dan group pemilik sesuai divisi.
6. Gunakan `chmod 770` pada kedua direktori.
7. Uji akses menggunakan `sudo -u`: anggota divisi sendiri harus bisa membuat file, sedangkan user dari divisi lain harus ditolak.
8. Periksa hasilnya menggunakan `id`, `getent group`, dan `ls -ld`.

Perintah konfigurasi direktori:

```bash
sudo mkdir -p /srv/permission-lab/multimedia-room
sudo mkdir -p /srv/permission-lab/programmer-room

sudo chown root:multimedia /srv/permission-lab/multimedia-room
sudo chown root:programmer /srv/permission-lab/programmer-room

sudo chmod 770 /srv/permission-lab/multimedia-room
sudo chmod 770 /srv/permission-lab/programmer-room
```

Contoh pengujian:

```bash
sudo -u andi touch /srv/permission-lab/multimedia-room/andi.txt
sudo -u cici touch /srv/permission-lab/multimedia-room/cici.txt

sudo -u cici touch /srv/permission-lab/programmer-room/cici.txt
sudo -u andi touch /srv/permission-lab/programmer-room/andi.txt
```

Hasil yang diharapkan:

- Andi berhasil membuat file di folder Multimedia, tetapi ditolak di folder Programmer.
- Cici berhasil membuat file di folder Programmer, tetapi ditolak di folder Multimedia.
- Budi mengikuti hak akses divisi Multimedia.
- Dodi mengikuti hak akses divisi Programmer.

# BAGIAN 13 — CHEAT SHEET

| Command | Fungsi |
|---|---|
| `whoami` | Melihat user aktif |
| `id` | Melihat UID, GID, dan group |
| `groups` | Melihat group user |
| `adduser` | Membuat user secara interaktif |
| `useradd` | Membuat user dengan opsi |
| `usermod` | Mengubah akun user |
| `deluser` | Menghapus user |
| `passwd` | Mengatur password |
| `groupadd` | Membuat group |
| `groupdel` | Menghapus group |
| `getent` | Membaca database user/group |
| `chmod` | Mengubah permission |
| `chown` | Mengubah owner dan/atau group |
| `chgrp` | Mengubah group pemilik |
| `umask` | Mengatur permission default |
| `setfacl` | Mengatur ACL |
| `getfacl` | Melihat ACL |
| `chage` | Mengatur masa berlaku password |
| `sudo` | Menjalankan perintah administratif |
| `su` | Berpindah user |

---

# EVALUASI PRAKTIK MAHASISWA

Mahasiswa harus mampu membuktikan:

1. Perbedaan user `root` dan user biasa.
2. Perbedaan `adduser` dan `useradd`.
3. Perbedaan primary group dan supplementary group.
4. Fungsi opsi `-aG` pada `usermod`.
5. Arti permission `755`, `644`, `700`, `770`, `775`, dan `777`.
6. Perbedaan `chmod`, `chown`, dan `chgrp`.
7. Perbedaan permission file dan direktori.
8. Pengujian sembilan kombinasi Owner, Group, Others untuk Read, Write, Execute.
9. Fungsi SGID, SUID, Sticky Bit, ACL, dan `umask`.
10. Membuktikan akses yang diizinkan berhasil dan akses yang tidak diizinkan ditolak.

**Indikator keberhasilan:** Mahasiswa dapat membangun lingkungan multiuser, mengelola group, mengatur ownership dan permission, serta menjelaskan alasan suatu user diizinkan atau ditolak saat mengakses file/folder.

## Urutan pengajaran yang disarankan

| Tahap | Materi |
|---|---|
| 1 | User dan Group |
| 2 | Permission `rwx` dan `chmod` |
| 3 | Ownership `chown` dan `chgrp` |
| 4 | Praktik tiga kelas akses: Owner, Group, Others |
| 5 | Permission direktori dan studi kasus dua divisi |
| 6 | SGID, SUID, dan Sticky Bit |
| 7 | ACL dan `umask` |
| 8 | Administrasi user lanjutan dan praktik akhir |

**Catatan:** Mulai dari user, group, `chmod`, dan `chown` sampai mahasiswa benar-benar paham. Materi ACL, SUID, SGID, Sticky Bit, dan `umask` dapat diberikan sebagai tingkat lanjutan.
