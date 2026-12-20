# Install Bottles lewat Flatpak (berlaku hampir di semua distro dan sudah membawa runner bawaan), sementara Wine dipasang langsung lewat manajer paket distro masing-masing. [1] (https://usebottles.com/download/)

1. Instal Bottles (Direkomendasikan — Semua Distro)

Metode resmi dan paling stabil untuk memasang Bottles adalah melalui Flathub. [1] (https://flathub.org/id/apps/com.usebottles.bottles), [2] (https://usebottles.com/download/)
1. Pastikan Flatpak sudah terpasang:
	• Ubuntu / Linux Mint / Debian: sudo apt install flatpak
	• Fedora: (sudah terpasang secara bawaan)
	• Arch Linux: sudo pacman -S flatpak
2. Tambahkan repositori Flathub:bash
flatpak remote-add --if-not-exists flathub https://flathub.org
Gunakan kode dengan hati-hati.
3. Instal dan jalankan Bottles:bash
flatpak install flathub com.usebottles.bottles
flatpak run com.usebottles.bottles
Gunakan kode dengan hati-hati.
(Catatan: Setelah terinstal, kamu tidak perlu instal Wine lagi secara terpisah karena Bottles akan mengunduh runner-nya sendiri saat pertama kali dibuka.)

2. Instal Wine Secara Langsung (Per Distro)

Pilih perintah di bawah jika kamu ingin menjalankan .exe langsung dari terminal atau manajer file tanpa perantara Bottles:
• Ubuntu / Linux Mint (versi bawaan repositori):bash
sudo dpkg --add-architecture i386
sudo apt update
sudo apt install wine64 wine32
Gunakan kode dengan hati-hati.
(Untuk versi terbaru langsung dari pengembang, ikuti panduan repositori resmi di WineHQ).
• Fedora:bash
sudo dnf install wine
Gunakan kode dengan hati-hati.
• Arch Linux / Manjaro:
(Pastikan repositori [multilib] sudah aktif di /etc/pacman.conf) [1] (https://www.winehq.org/), [2] (https://linuxcapable.com/how-to-install-wine-on-ubuntu-linux/)
bash
sudo pacman -S wine wine-mono wine-gecko
Gunakan kode dengan hati-hati.
Setelah selesai, jalankan winecfg di terminal satu kali untuk membuat direktori konfigurasi awal (~/.wine) dan memasang komponen pendukung seperti Wine Mono. [1] (https://www.linux.org/threads/how-to-install-wine-in-ubuntu-24-04.51052/)
Kalau kamu mau lanjut ke pengaturan awal, beri tahu:
• Distro Linux spesifik yang sedang dipakai (beserta versinya, misal Ubuntu 24.04 atau Fedora)
• Aplikasi atau game Windows yang mau dijalankan
• Kendala atau pesan error kalau ada yang gagal saat instalasi
Aku bisa pandu langkah konfigurasi atau pembuatan bottle pertamanya.
