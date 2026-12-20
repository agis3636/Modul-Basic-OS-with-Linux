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

Pada pengujian satu file, kita gunakan:

- **Andi:** Owner file.
- **Budi:** Anggota group pemilik file.
- **Cici:** Others karena bukan owner dan bukan anggota group pemilik file.
- **Dodi:** Juga termasuk Others untuk file tersebut.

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

# BAGIAN 6 — PRAKTIK UTAMA: UJI 9 KOMBINASI OWNER, GROUP, OTHERS

## 6.1 Tujuan dan susunan user

Kita gunakan file dengan ownership `andi:multimedia`.

| User | Posisi terhadap file |
|---|---|
| Andi | Owner |
| Budi | Group (`multimedia`) |
| Cici | Others |
| Dodi | Others |

**Aturan penting:** Linux memeriksa kelas permission secara berurutan: Owner, lalu Group, lalu Others. Jika user adalah Owner, Linux menggunakan permission Owner; hak Group tidak dipakai sebagai pengganti meskipun user juga anggota group tersebut.

## 6.2 Siapkan direktori dan file

Buat direktori latihan:

```bash
sudo mkdir -p /srv/permission-lab
```

`mkdir` membuat direktori; `-p` membuat direktori induk yang belum ada dan tidak error hanya karena direktori tujuan sudah ada.

Izinkan semua user melewati direktori latihan:

```bash
sudo chmod 755 /srv/permission-lab
```

Buat file teks:

```bash
sudo touch /srv/permission-lab/data.txt
```

Isi file:

```bash
echo "Ini adalah data pengujian Linux" | sudo tee /srv/permission-lab/data.txt
```

- `echo`: menghasilkan teks.
- `|`: mengirim output ke perintah berikutnya.
- `tee`: menulis input ke file dan menampilkan output.
- `sudo`: menjalankan `tee` dengan hak administrator.

Atur owner dan group:

```bash
sudo chown andi:multimedia /srv/permission-lab/data.txt
```

## 6.3 Siapkan file executable untuk pengujian `x`

Untuk menguji execute secara terpisah, gunakan program Linux yang sudah berupa executable biner. Jangan gunakan script teks dengan permission `x` saja karena interpreter script juga perlu membaca isi script.

Salin program `ls`:

```bash
sudo cp /usr/bin/ls /srv/permission-lab/uji-bin
sudo chown andi:multimedia /srv/permission-lab/uji-bin
```

Periksa file:

```bash
file /srv/permission-lab/uji-bin
```

`file` mengidentifikasi jenis file. Hasilnya seharusnya menunjukkan executable biner ELF pada sistem Linux umum.

## 6.4 Uji permission OWNER — Andi

### A. Owner hanya mendapatkan Read

```bash
sudo chmod 400 /srv/permission-lab/data.txt
```

Uji Andi:

```bash
sudo -u andi cat /srv/permission-lab/data.txt
```

Hasil: **berhasil membaca**.

Uji Budi dan Cici:

```bash
sudo -u budi cat /srv/permission-lab/data.txt
sudo -u cici cat /srv/permission-lab/data.txt
```

Hasil: **Permission denied**.

### B. Owner hanya mendapatkan Write

```bash
sudo chmod 200 /srv/permission-lab/data.txt
```

Uji Andi:

```bash
sudo -u andi sh -c 'echo "Ditulis Andi" >> /srv/permission-lab/data.txt'
```

Hasil: **berhasil menulis**. Andi tidak dapat membaca file pada permission ini.

Uji Budi dan Cici dengan perintah yang sama, tetapi ganti username. Hasilnya **Permission denied**.

### C. Owner hanya mendapatkan Execute

```bash
sudo chmod 100 /srv/permission-lab/uji-bin
```

Uji Andi:

```bash
sudo -u andi /srv/permission-lab/uji-bin --version
```

Hasil: program berhasil dijalankan.

Uji Budi dan Cici dengan perintah yang sama. Hasilnya **Permission denied**.

## 6.5 Uji permission GROUP — Budi

### A. Group hanya mendapatkan Read

```bash
sudo chmod 040 /srv/permission-lab/data.txt
```

Uji Budi:

```bash
sudo -u budi cat /srv/permission-lab/data.txt
```

Hasil: **berhasil membaca**.

Andi dan Cici akan ditolak. Andi ditolak karena kelas Owner berlaku lebih dahulu dan permission Owner saat ini kosong.

### B. Group hanya mendapatkan Write

```bash
sudo chmod 020 /srv/permission-lab/data.txt
```

Uji Budi:

```bash
sudo -u budi sh -c 'echo "Ditulis Budi" >> /srv/permission-lab/data.txt'
```

Hasil: **berhasil menulis**. Group tidak memiliki hak read pada pengujian ini.

Andi dan Cici akan ditolak.

### C. Group hanya mendapatkan Execute

```bash
sudo chmod 010 /srv/permission-lab/uji-bin
```

Uji Budi:

```bash
sudo -u budi /srv/permission-lab/uji-bin --version
```

Hasil: program berhasil dijalankan. Andi dan Cici akan ditolak.

## 6.6 Uji permission OTHERS — Cici

### A. Others hanya mendapatkan Read

```bash
sudo chmod 004 /srv/permission-lab/data.txt
```

Uji Cici:

```bash
sudo -u cici cat /srv/permission-lab/data.txt
```

Hasil: **berhasil membaca**. Andi dan Budi ditolak.

### B. Others hanya mendapatkan Write

```bash
sudo chmod 002 /srv/permission-lab/data.txt
```

Uji Cici:

```bash
sudo -u cici sh -c 'echo "Ditulis Cici" >> /srv/permission-lab/data.txt'
```

Hasil: **berhasil menulis**. Others tidak memiliki hak read pada pengujian ini.

Andi dan Budi akan ditolak.

### C. Others hanya mendapatkan Execute

```bash
sudo chmod 001 /srv/permission-lab/uji-bin
```

Uji Cici:

```bash
sudo -u cici /srv/permission-lab/uji-bin --version
```

Hasil: program berhasil dijalankan. Andi dan Budi akan ditolak.

## 6.7 Matriks 9 kombinasi permission

| Kelas | Read (`r`) | Write (`w`) | Execute (`x`) |
|---|---|---|---|
| Owner — Andi | `chmod 400` | `chmod 200` | `chmod 100` |
| Group — Budi | `chmod 040` | `chmod 020` | `chmod 010` |
| Others — Cici | `chmod 004` | `chmod 002` | `chmod 001` |

Setiap perintah `chmod` di atas **mengganti seluruh permission** file dengan nilai tersebut, bukan menambahkan permission secara bertahap.

## 6.8 Cara memeriksa akses tanpa mencoba membaca/menulis file

Cek read:

```bash
sudo -u andi test -r /srv/permission-lab/data.txt && echo "BISA READ" || echo "DITOLAK"
```

Cek write:

```bash
sudo -u budi test -w /srv/permission-lab/data.txt && echo "BISA WRITE" || echo "DITOLAK"
```

Cek execute:

```bash
sudo -u cici test -x /srv/permission-lab/uji-bin && echo "BISA EXECUTE" || echo "DITOLAK"
```

| Syntax | Fungsi |
|---|---|
| `sudo -u andi` | Menjalankan perintah sebagai Andi |
| `test -r` | Memeriksa hak read |
| `test -w` | Memeriksa hak write |
| `test -x` | Memeriksa hak execute |
| `&&` | Menjalankan perintah berikutnya jika perintah sebelumnya berhasil |
| `||` | Menjalankan perintah berikutnya jika perintah sebelumnya gagal |
| `echo` | Menampilkan hasil pemeriksaan |

---

# BAGIAN 7 — PERMISSION DIREKTORI DAN SIMULASI DIVISI

Permission direktori memiliki arti berbeda dari permission file:

| Permission | Arti pada direktori |
|---|---|
| `r` | Melihat daftar nama isi direktori |
| `w` | Membuat, menghapus, atau mengganti nama isi direktori; biasanya harus disertai `x` |
| `x` | Masuk atau melewati direktori |

## 7.1 Membuat folder divisi

```bash
sudo mkdir -p /srv/permission-lab/multimedia-room
sudo mkdir -p /srv/permission-lab/programmer-room
```

Atur Owner dan Group:

```bash
sudo chown andi:multimedia /srv/permission-lab/multimedia-room
sudo chown cici:programmer /srv/permission-lab/programmer-room
```

Periksa:

```bash
ls -ld /srv/permission-lab/*-room
```

## 7.2 Menguji permission `770`

```bash
sudo chmod 770 /srv/permission-lab/multimedia-room
```

Artinya:

```text
rwx rwx ---
Owner Group Others
```

- Andi (Owner): dapat masuk, melihat, dan membuat file.
- Budi (Group multimedia): dapat masuk, melihat, dan membuat file.
- Cici/Dodi (Others): tidak dapat mengakses folder.

Uji:

```bash
sudo -u andi touch /srv/permission-lab/multimedia-room/andi.txt
sudo -u budi touch /srv/permission-lab/multimedia-room/budi.txt
sudo -u cici ls /srv/permission-lab/multimedia-room
```

Dua perintah pertama berhasil; perintah ketiga ditolak.

## 7.3 Menguji permission `775`

```bash
sudo chmod 775 /srv/permission-lab/programmer-room
```

Artinya:

```text
rwx rwx r-x
Owner Group Others
```

- Cici (Owner) dan Dodi (Group programmer): akses penuh.
- Andi/Budi (Others): dapat masuk dan melihat nama isi folder, tetapi tidak dapat membuat file.

Uji sebagai Andi:

```bash
sudo -u andi ls /srv/permission-lab/programmer-room
sudo -u andi touch /srv/permission-lab/programmer-room/andi.txt
```

`ls` dapat berhasil, sedangkan `touch` ditolak karena Others tidak memiliki write.

## 7.4 Menguji permission `777`

```bash
sudo chmod 777 /srv/permission-lab/programmer-room
```

Artinya Owner, Group, dan Others mendapat `rwx`. Semua user yang dapat mencapai direktori tersebut bisa melihat dan membuat/menghapus isi folder.

> `777` tidak disarankan untuk folder produksi karena semua user lokal dapat mengubah isinya. Untuk folder bersama yang memerlukan pembatasan penghapusan, pelajari Sticky Bit.

---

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

# BAGIAN 12 — PRAKTIK AKHIR: SIMULASI PERUSAHAAN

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
3. Masukkan setiap user ke group yang sesuai.
4. Buat folder `/srv/perusahaan/multimedia-room` dan `/srv/perusahaan/programmer-room`.
5. Atur Owner dan Group masing-masing folder.
6. Atur permission `770` agar hanya Owner dan Group yang dapat mengakses.
7. Ubah permission menjadi `775`, lalu uji akses Others: boleh masuk dan membaca nama isi folder, tetapi tidak boleh membuat file.
8. Ubah permission menjadi `777`, lalu uji bahwa Others dapat membuat file. Setelah uji, kembalikan permission ke nilai yang aman.
9. Buat file laporan pada masing-masing folder.
10. Terapkan SGID pada folder bersama agar group file baru diwariskan.
11. Gunakan ACL untuk memberikan akses baca kepada satu user dari divisi lain.
12. Buat folder pertukaran file dengan Sticky Bit.
13. Uji permission Owner, Group, dan Others menggunakan `r`, `w`, dan `x`.
14. Verifikasi dengan `id`, `groups`, `ls -l`, `ls -ld`, `getfacl`, dan `getent group`.

Contoh membuat folder divisi:

```bash
sudo mkdir -p /srv/perusahaan/multimedia-room
sudo mkdir -p /srv/perusahaan/programmer-room

sudo chown root:multimedia /srv/perusahaan/multimedia-room
sudo chown root:programmer /srv/perusahaan/programmer-room

sudo chmod 2770 /srv/perusahaan/multimedia-room
sudo chmod 2770 /srv/perusahaan/programmer-room
```

Verifikasi:

```bash
ls -ld /srv/perusahaan/*
```

**Hasil yang diharapkan:** User Multimedia tidak dapat mengakses folder Programmer dan sebaliknya. Akses lintas divisi hanya diberikan jika administrator mengaturnya melalui permission Others atau ACL.

---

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
