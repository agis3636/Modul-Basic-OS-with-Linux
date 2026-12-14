## Dokumentasi instalasi Docker Engine**

**Docker – Install Docker Engine on Ubuntu**

![https://docs.docker.com/engine/install/ubuntu/](https://docs.docker.com/engine/install/ubuntu/?utm_source=chatgpt.com)


### **2. Dokumentasi konfigurasi user tanpa sudo**

**Docker – Linux Post-installation Steps**

[https://docs.docker.com/engine/install/linux-postinstall/](https://docs.docker.com/engine/install/linux-postinstall?utm_source=chatgpt.com)


---
---
---


## 1. Instalasi Dependensi

Jalankan perintah:

```
sudo apt update
sudo apt install ca-certificates curl -y
```

**Penjelasan syntax:**

| Syntax            | Fungsi                                                                                  |
| ----------------- | --------------------------------------------------------------------------------------- |
| `sudo`            | Menjalankan perintah dengan hak akses administrator (root).                             |
| `apt`             | Package manager untuk mengelola aplikasi di Ubuntu.                                     |
| `update`          | Memperbarui daftar informasi paket dari repository. Bukan memperbarui seluruh aplikasi. |
| `install`         | Menginstal paket aplikasi.                                                              |
| `ca-certificates` | Menyediakan sertifikat CA untuk memverifikasi koneksi SSL/TLS.                          |
| `curl`            | Tool untuk mengambil data dari URL melalui terminal.                                    |
| `-y`              | Menyetujui konfirmasi instalasi secara otomatis.                                        |

**Mengapa perlu dependensi ini?**

Sebelum menginstal Docker, kita membutuhkan `curl` untuk mengambil GPG Key dari server Docker dan `ca-certificates` untuk memastikan koneksi HTTPS dapat diverifikasi.

---

## 2. Menambahkan GPG Key Docker

Jalankan:

```
sudo install -m 0755 -d /etc/apt/keyrings

sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg \
-o /etc/apt/keyrings/docker.asc

sudo chmod a+r /etc/apt/keyrings/docker.asc
```

**Perintah pertama:**

```
sudo install -m 0755 -d /etc/apt/keyrings
```

| Syntax              | Fungsi                                                                                  |
| ------------------- | --------------------------------------------------------------------------------------- |
| `install`           | Utilitas Linux untuk membuat direktori atau menyalin file dengan pengaturan permission. |
| `-m`                | Menentukan permission atau mode direktori.                                              |
| `0755`              | Owner memiliki hak read, write, execute. Group dan other memiliki read dan execute.     |
| `-d`                | Membuat direktori.                                                                      |
| `/etc/apt/keyrings` | Lokasi penyimpanan GPG Key untuk repository APT.                                        |

Tujuannya adalah membuat direktori untuk menyimpan kunci verifikasi repository.

**Perintah kedua:**

```
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg \
-o /etc/apt/keyrings/docker.asc
```

| Syntax       | Fungsi                                                        |
| ------------ | ------------------------------------------------------------- |
| `curl`       | Mengambil file dari alamat URL.                               |
| `-f`         | Menganggap HTTP error sebagai kegagalan.                      |
| `-s`         | Silent, tidak menampilkan progress.                           |
| `-S`         | Tetap menampilkan pesan error ketika menggunakan silent mode. |
| `-L`         | Mengikuti redirect URL.                                       |
| URL          | Lokasi GPG Key resmi Docker.                                  |
| `-o`         | Menentukan nama dan lokasi file hasil download.               |
| `docker.asc` | Nama file GPG Key yang disimpan.                              |

**Perintah ketiga:**

```
sudo chmod a+r /etc/apt/keyrings/docker.asc
```

| Syntax  | Fungsi                                   |
| ------- | ---------------------------------------- |
| `chmod` | Mengubah permission file atau direktori. |
| `a`     | All, seluruh pengguna.                   |
| `+r`    | Menambahkan izin membaca (read).         |

Tujuannya agar seluruh proses APT dapat membaca GPG Key tersebut.

**Apa fungsi GPG Key?**

GPG Key digunakan APT untuk memverifikasi tanda tangan paket dan memastikan paket berasal dari repository yang dipercaya, bukan paket yang dimodifikasi pihak lain.

---

## 3. Menambahkan Repository Resmi Docker

Jalankan:

```
sudo tee /etc/apt/sources.list.d/docker.sources <<EOF
Types: deb
URIs: https://download.docker.com/linux/ubuntu
Suites: $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}")
Components: stable
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/docker.asc
EOF
```

**Penjelasan syntax utama:**

| Syntax                     | Fungsi                                                                   |
| -------------------------- | ------------------------------------------------------------------------ |
| `tee`                      | Menulis input ke sebuah file sekaligus dapat menampilkannya ke terminal. |
| `/etc/apt/sources.list.d/` | Direktori konfigurasi repository tambahan APT.                           |
| `docker.sources`           | File konfigurasi repository Docker.                                      |
| `<<EOF`                    | Here-document, mengirimkan teks beberapa baris sebagai input perintah.   |
| `EOF`                      | Penanda akhir input.                                                     |

**Penjelasan isi konfigurasi:**

| Konfigurasi          | Fungsi                                                |
| -------------------- | ----------------------------------------------------- |
| `Types: deb`         | Menentukan jenis repository paket Debian.             |
| `URIs:`              | Menentukan URL repository Docker.                     |
| `Suites:`            | Menentukan versi atau codename Ubuntu yang digunakan. |
| `Components: stable` | Memilih channel paket stabil Docker.                  |
| `Architectures:`     | Menentukan arsitektur CPU yang digunakan.             |
| `Signed-By:`         | Menentukan GPG Key untuk memverifikasi repository.    |

**Memahami perintah yang berada di dalam konfigurasi:**

```
. /etc/os-release
```

Membaca informasi sistem operasi Ubuntu, termasuk codename versinya.

```
echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}"
```

Menampilkan codename Ubuntu. Jika `UBUNTU_CODENAME` tersedia, variabel tersebut digunakan. Jika tidak, menggunakan `VERSION_CODENAME`.

```
dpkg --print-architecture
```

Menampilkan arsitektur paket sistem, misalnya `amd64` atau `arm64`.

**Mengapa repository perlu ditambahkan?**

Agar APT dapat menemukan dan mengunduh Docker Engine langsung dari repository resmi Docker, bukan mengandalkan repository bawaan Ubuntu.

---

## 4. Instalasi Docker Engine

Jalankan:

```
sudo apt update

sudo apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin -y
```

**Penjelasan paket:**

| Paket                   | Fungsi                                                                          |
| ----------------------- | ------------------------------------------------------------------------------- |
| `docker-ce`             | Docker Community Edition, komponen utama Docker Engine.                         |
| `docker-ce-cli`         | Command Line Interface untuk menjalankan perintah Docker.                       |
| `containerd.io`         | Container runtime yang digunakan Docker untuk mengelola siklus hidup container. |
| `docker-buildx-plugin`  | Plugin untuk proses build atau pembuatan Docker image.                          |
| `docker-compose-plugin` | Plugin untuk mengelola beberapa container menggunakan file Compose.             |

**Mengapa menjalankan `apt update` lagi?**

Karena repository Docker baru saja ditambahkan. APT perlu mengambil daftar paket terbaru dari repository tersebut sebelum proses instalasi.

---

## 5. Verifikasi Docker Engine

Jalankan:

```
sudo systemctl status docker
```

**Penjelasan syntax:**

| Syntax      | Fungsi                                                        |
| ----------- | ------------------------------------------------------------- |
| `systemctl` | Mengelola service pada sistem Linux yang menggunakan systemd. |
| `status`    | Melihat status service.                                       |
| `docker`    | Nama service Docker Engine.                                   |

Target hasil:

```
Active: active (running)
```

Artinya service Docker sedang berjalan.

Untuk keluar dari tampilan status, tekan `q`.

Selanjutnya lakukan pengujian:

```
sudo docker run hello-world
```

**Penjelasan syntax:**

| Syntax        | Fungsi                                               |
| ------------- | ---------------------------------------------------- |
| `docker`      | Menjalankan Docker CLI.                              |
| `run`         | Membuat dan menjalankan container dari sebuah image. |
| `hello-world` | Nama image yang digunakan untuk pengujian.           |

**Apa yang terjadi ketika perintah dijalankan?**

1. Docker mencari image `hello-world` di penyimpanan lokal.
2. Jika belum tersedia, Docker mengunduh image dari registry Docker Hub.
3. Docker membuat container dari image tersebut.
4. Container menjalankan program pengujian.
5. Terminal menampilkan pesan `Hello from Docker!`.

Jika pesan tersebut muncul, Docker Engine berhasil diinstal dan dapat menjalankan container.

---

## 6. Konfigurasi User agar Tidak Perlu sudo

Secara default, Docker memerlukan hak akses administrator untuk mengakses Docker daemon melalui Docker socket.

Untuk menjalankan Docker menggunakan user biasa, tambahkan user ke grup `docker`.

Jalankan:

```
sudo usermod -aG docker server
```

**Penjelasan syntax:**

| Syntax    | Fungsi                                                          |
| --------- | --------------------------------------------------------------- |
| `usermod` | Mengubah konfigurasi akun pengguna Linux.                       |
| `-a`      | Append, menambahkan keanggotaan grup tanpa menghapus grup lain. |
| `-G`      | Menentukan supplementary group yang akan ditambahkan.           |
| `docker`  | Nama grup Docker.                                               |
| `server`  | Nama user Linux yang akan ditambahkan ke grup.                  |

**Mengaktifkan keanggotaan grup**

Jalankan:

```
newgrp docker
```

Perintah ini membuat shell baru dengan grup `docker` sebagai grup aktif. Dengan demikian, user dapat langsung menguji akses tanpa harus logout terlebih dahulu.

Alternatifnya, logout dan login kembali agar keanggotaan grup diterapkan pada sesi baru.

**Pengujian tanpa sudo**

```
docker run hello-world
```

Jika berhasil menampilkan:

```
Hello from Docker!
```

Artinya user `server` sudah dapat menjalankan Docker tanpa menggunakan `sudo`.

**Catatan keamanan:**

Keanggotaan grup `docker` memberikan kemampuan yang setara dengan hak akses root pada host dalam praktiknya. Karena itu, hanya tambahkan user tepercaya ke grup tersebut.

---

