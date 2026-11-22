# Reset Password Ubuntu Desktop

**Tujuan:** Mengganti password akun Ubuntu yang lupa tanpa install ulang, lalu menangani GNOME Keyring bila diminta.

> Gunakan cara ini hanya pada komputer milik sendiri atau yang memang diizinkan. Jika disk memakai enkripsi LUKS, passphrase enkripsi tetap diperlukan.

## 1. Reset lewat GUI

**Syarat:** Ada akun administrator lain yang masih bisa login.

1. Login dengan akun administrator.
2. Buka **Settings → System → Users**.
3. Klik **Unlock**, lalu masukkan password administrator.
4. Pilih akun yang lupa password.
5. Klik bagian **Password**, pilih pengaturan password, lalu masukkan password baru.
6. Klik **Change**.

![Ubuntu Settings - Users dan Change Password](https://itsfoss.com/content/images/2023/05/change-password.png)

*Sumber gambar: [It's FOSS — Change User Password in Ubuntu](https://itsfoss.com/change-password-ubuntu/).*

## 2. Reset lewat Recovery Mode (CLI)

Gunakan cara ini jika satu-satunya akun tidak bisa login.

### Langkah 1 — Masuk GRUB

1. Restart komputer.
2. Saat komputer mulai boot, tampilkan GRUB:
   - BIOS: tahan `Shift`.
   - UEFI: tekan `Esc` berulang kali.
3. Pilih **Advanced options for Ubuntu**.

![GRUB - Advanced options for Ubuntu](https://itsfoss.com/content/images/wordpress/2012/07/new-grub-menu-ubuntu.png)

*Sumber gambar: [It's FOSS — Reset Forgotten Ubuntu Password](https://itsfoss.com/how-to-hack-ubuntu-password/).*

### Langkah 2 — Pilih Recovery Mode

Pilih kernel yang diakhiri tulisan **(recovery mode)**, lalu tekan `Enter`.

![GRUB - pilih recovery mode](https://itsfoss.com/content/images/wordpress/2012/07/boot-into-recovery-mode-ubuntu.jpg)

*Sumber gambar: [It's FOSS — Reset Forgotten Ubuntu Password](https://itsfoss.com/how-to-hack-ubuntu-password/).*

### Langkah 3 — Masuk root shell

Di Recovery Menu, pilih:

```text
root - Drop to root shell prompt
```

![Recovery Menu - Drop to root shell prompt](https://itsfoss.com/content/images/wordpress/2012/07/drop-to-root-prompt-1.png)

*Sumber gambar: [It's FOSS — Reset Forgotten Ubuntu Password](https://itsfoss.com/how-to-hack-ubuntu-password/).*

### Langkah 4 — Jalankan perintah reset

**4.1. Aktifkan akses tulis filesystem:**

```bash
mount -o remount,rw /
```

| Bagian syntax | Fungsi |
|---|---|
| `mount` | Mengelola mount filesystem |
| `-o` | Menentukan opsi mount |
| `remount` | Memasang ulang filesystem yang sudah ter-mount |
| `rw` | Mengaktifkan akses baca/tulis (*read-write*) |
| `/` | Root filesystem Ubuntu |

**4.2. Lihat username:**

```bash
ls /home
```

`ls` menampilkan isi direktori; `/home` biasanya berisi folder milik pengguna. Gunakan nama folder akun yang benar sebagai username.

**4.3. Ganti password:**

```bash
passwd NAMA_USER
```

Ganti `NAMA_USER` dengan username sebenarnya, misalnya `passwd mahasiswa1`.

| Bagian syntax | Fungsi |
|---|---|
| `passwd` | Perintah untuk mengubah password akun |
| `NAMA_USER` | Username yang password-nya akan diubah |

Ketik password baru dua kali. **Karakter password tidak tampil saat diketik; itu normal.** Pastikan muncul pesan `password updated successfully`.

![Contoh terminal: remount, melihat user, dan passwd](https://www.psychocats.net/ubuntu/images/resetpassword01.jpg)

*Sumber gambar: [Psychocats — How to reset your password in Ubuntu](https://psychocats.net/ubuntu/resetpassword).*

### Langkah 5 — Restart

```bash
reboot
```

`reboot` menjalankan ulang komputer agar Ubuntu kembali boot normal.

## 3. Login desktop dan menangani GNOME Keyring

**Penting:** Setelah reset dengan `passwd` dan restart, login GUI Ubuntu tetap menggunakan password baru. GNOME Keyring adalah penyimpanan terenkripsi untuk password dan secret aplikasi. Karena reset lewat Recovery Mode tidak mengetahui password keyring lama, keyring mungkin tidak terbuka otomatis.

### Langkah 1 — Login ke Ubuntu Desktop

Di layar login, masukkan username dan **password baru** yang dibuat pada Recovery Mode.

![Layar login Ubuntu](https://itsfoss.com/content/images/2024/04/ubuntu-24-04-log-in.jpg)

*Sumber gambar: [It's FOSS — Ubuntu 24.04 login screen](https://itsfoss.com/ubuntu-24-04-vs-22-04/).*

### Langkah 2 — Jika muncul permintaan Unlock Login Keyring

Jika muncul pesan **“The login keyring did not get unlocked when you logged into your computer”**:

- Jika password keyring lama masih ingat, masukkan password lama untuk membuka keyring.
- Jika password keyring lama sudah lupa, klik **Cancel**. Ini tidak membatalkan login Ubuntu; desktop tetap dapat digunakan. Lanjutkan ke langkah berikutnya.

![Dialog Unlock Login Keyring dengan tombol Cancel](https://itsfoss.com/content/images/wordpress/2020/03/enter-password-to-unlock-your-login-keyring-ubuntu.jpg)

*Sumber gambar: [It's FOSS — The Keyring Concept in Ubuntu](https://itsfoss.com/ubuntu-keyring/).*

### Langkah 3 — Buka Passwords and Keys

1. Tekan tombol `Super` (tombol Windows).
2. Cari **Passwords and Keys**.
3. Buka aplikasi tersebut. Nama paket/aplikasinya adalah **Seahorse**.

![Aplikasi Passwords and Keys](https://itsfoss.com/content/images/wordpress/2020/03/keyring-pasword-ubuntu.png)

*Sumber gambar: [It's FOSS — The Keyring Concept in Ubuntu](https://itsfoss.com/ubuntu-keyring/).*

### Kondisi A — Masih ingat password keyring lama

1. Di bagian **Passwords**, pilih **Login**.
2. Klik kanan **Login** → **Change Password**.
3. Isi:
   - **Old password:** password keyring lama.
   - **New password:** password Ubuntu yang baru.
   - **Confirm password:** ulangi password baru.
4. Klik **Continue/Change**.

![Menu Login Keyring - Change Password](https://blogs.ethz.ch/isgdmath/files/2016/02/gnome_keyring_change_password.png)

*Sumber gambar: [ETH Zurich — Changing your password](https://blogs.ethz.ch/isgdmath/change-password/).*

![Dialog perubahan password keyring](https://i.sstatic.net/doJ20.png)

*Sumber gambar: [Ask Ubuntu — Keyring password prompt](https://askubuntu.com/questions/867/how-can-i-stop-being-prompted-to-unlock-the-default-keyring-on-boot).*

### Kondisi B — Password keyring lama juga lupa

Password lama tidak bisa diganti tanpa membukanya. Buat keyring baru:

1. Di **Passwords and Keys**, klik kanan **Login** → **Delete**.
2. Konfirmasi penghapusan.
3. Klik tombol **+** di kiri atas.
4. Pilih **Password Keyring**.
5. Beri nama `Login`, klik **Add**.
6. Masukkan password baru Ubuntu pada kolom password dan konfirmasi.
7. Klik **Continue**. Jika perlu, klik kanan keyring baru dan pilih **Set as default**.

![Menu Delete pada Login Keyring](https://itsfoss.com/content/images/wordpress/2020/03/delete-keyring-ubuntu.jpg)

*Sumber gambar: [It's FOSS — Reset Forgotten Ubuntu Password](https://itsfoss.com/how-to-hack-ubuntu-password/).*

![Pilihan membuat Password Keyring baru](https://lcom.static.linuxfound.org/sites/lcom/files/seahorse_1.jpg)

*Sumber gambar: [Linux.com — How to Manage PGP and SSH Keys with Seahorse](https://www.linux.com/topic/desktop/how-manage-pgp-and-ssh-keys-seahorse/).*

> **Perhatian:** Menghapus Login Keyring menghapus secret yang tersimpan di dalamnya. Password Wi-Fi, kredensial aplikasi, dan data rahasia terkait mungkin harus dimasukkan kembali. Lakukan hanya jika password keyring lama benar-benar tidak diketahui.

## Ringkasan perintah

| Perintah | Fungsi |
|---|---|
| `mount -o remount,rw /` | Membuat root filesystem dapat ditulis |
| `ls /home` | Melihat folder akun pengguna |
| `passwd NAMA_USER` | Mengganti password akun |
| `reboot` | Restart komputer |
| `seahorse` | Membuka aplikasi Passwords and Keys, jika terpasang |

Jika Passwords and Keys belum terpasang, setelah berhasil login ke desktop jalankan:

```bash
sudo apt update
sudo apt install seahorse
seahorse
```

| Syntax | Fungsi |
|---|---|
| `sudo` | Menjalankan perintah dengan hak administrator |
| `apt update` | Memperbarui daftar paket dari repository |
| `apt install seahorse` | Memasang aplikasi Seahorse |
| `seahorse` | Membuka aplikasi Passwords and Keys |

## Referensi

- [Ubuntu — Recovery Mode](https://wiki.ubuntu.com/Recovery_mode)
- [Ubuntu — How to enter recovery mode](https://ubuntu.com/docs/authd/stable-docs/howto/enter-recovery-mode/)
- [Ask Ubuntu — Reset a lost administrative password](https://askubuntu.com/questions/24006/how-do-i-reset-a-lost-administrative-password)
- [Ubuntu Help — Change your password](https://help.ubuntu.com/stable/ubuntu-help/user-changepassword.html)
- [GNOME Help — Update the keyring password](https://help.gnome.org/seahorse/keyring-update-password.html)
- [GNOME Help — Create a new keyring](https://help.gnome.org/seahorse/keyring-create.html)
