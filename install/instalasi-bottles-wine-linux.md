# Panduan Instalasi Bottles dan Wine di Linux

Cara paling praktis untuk menjalankan aplikasi Windows di Linux adalah memasang **Bottles** lewat Flatpak (berlaku hampir di semua distro dan sudah membawa runner bawaan), sementara **Wine** dipasang langsung lewat manajer paket distro masing-masing.

---

## 1. Instal Bottles (Direkomendasikan — Semua Distro)

Metode resmi dan paling stabil untuk memasang Bottles adalah melalui Flathub.

1. **Pastikan Flatpak sudah terpasang:**
   * **Ubuntu / Linux Mint / Debian:**
     ```bash
     sudo apt install flatpak
     ```
   * **Fedora:** *(sudah terpasang secara bawaan)*
   * **Arch Linux:**
     ```bash
     sudo pacman -S flatpak
     ```

2. **Tambahkan repositori Flathub:**
   ```bash
   flatpak remote-add --if-not-exists flathub https://dl.flathub.org/repo/flathub.flatpakrepo
   ```

3. **Instal dan jalankan Bottles:**
   ```bash
   flatpak install flathub com.usebottles.bottles
   flatpak run com.usebottles.bottles
   ```

> **Catatan:** Setelah terinstal, kamu tidak perlu menginstal Wine lagi secara terpisah karena Bottles akan mengunduh runner-nya sendiri saat pertama kali dibuka.

---

## 2. Instal Wine Secara Langsung (Per Distro)

Pilih perintah di bawah jika kamu ingin menjalankan file `.exe` langsung dari terminal atau manajer file tanpa perantara Bottles:

### Ubuntu / Linux Mint (versi bawaan repositori)
```bash
sudo dpkg --add-architecture i386
sudo apt update
sudo apt install wine64 wine32
```
*(Untuk versi terbaru langsung dari pengembang, ikuti panduan repositori resmi di situs WineHQ).*

### Fedora
```bash
sudo dnf install wine
```

### Arch Linux / Manjaro
*(Pastikan repositori `[multilib]` sudah aktif di `/etc/pacman.conf`)*
```bash
sudo pacman -S wine wine-mono wine-gecko
```

### Konfigurasi Awal Wine
Setelah selesai instalasi, jalankan perintah berikut di terminal satu kali untuk membuat direktori konfigurasi awal (`~/.wine`) dan memasang komponen pendukung seperti Wine Mono:
```bash
winecfg
```
