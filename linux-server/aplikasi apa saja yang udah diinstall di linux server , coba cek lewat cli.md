Jalankan perintah berikut di terminal Ubuntu Server. Ini untuk menginventarisasi aplikasi yang sudah terpasang.

Belum sepenuhnya. `apt-mark showmanual` hanya menampilkan paket yang ditandai terinstal secara manual. Paket dependensi dan aplikasi dari metode instalasi lain belum tentu terlihat di sana.

Saya buatkan versi yang lebih lengkap.

## **1. Perintah inventory server**

Copy-paste seluruh perintah ini:

```
echo "=========================================="
echo "         UBUNTU SERVER INVENTORY"
echo "=========================================="

echo -e "\n===== 1. SEMUA PAKET APT/DPKG TERINSTALL ====="
dpkg-query -W -f='${db:Status-Status}\t${binary:Package}\t${Version}\n' 2>/dev/null \
| awk -F '\t' '$1 == "installed" {printf "%-45s %s\n", $2, $3}' \
| sort

echo -e "\n===== 2. PAKET YANG DIINSTALL MANUAL ====="
apt-mark showmanual | sort

echo -e "\n===== 3. SNAP APPLICATIONS ====="
if command -v snap >/dev/null 2>&1; then
    snap list
else
    echo "Snap tidak terinstall"
fi

echo -e "\n===== 4. FLATPAK APPLICATIONS ====="
if command -v flatpak >/dev/null 2>&1; then
    flatpak list --app
else
    echo "Flatpak tidak terinstall"
fi

echo -e "\n===== 5. DOCKER CONTAINERS ====="
if command -v docker >/dev/null 2>&1; then
    docker ps -a
else
    echo "Docker belum terinstall"
fi

echo -e "\n===== 6. DOCKER IMAGES ====="
if command -v docker >/dev/null 2>&1; then
    docker image ls
fi

echo -e "\n===== 7. SEMUA SERVICE (ACTIVE & INACTIVE) ====="
systemctl list-units --type=service --all --no-pager

echo -e "\n===== 8. SERVICE AKTIF ====="
systemctl list-units --type=service --state=active --all --no-pager

echo -e "\n===== 9. SERVICE BERJALAN (RUNNING) ====="
systemctl list-units --type=service --state=running --all --no-pager

echo -e "\n===== 10. SERVICE EXITED ====="
systemctl list-units --type=service --state=exited --all --no-pager

echo -e "\n===== 11. SERVICE NONAKTIF / STOP ====="
systemctl list-units --type=service --state=inactive --all --no-pager

echo -e "\n===== 12. SERVICE FAILED ====="
systemctl list-units --type=service --state=failed --all --no-pager

echo -e "\n===== 13. STATUS ENABLED / DISABLED SERVICE ====="
systemctl list-unit-files --type=service --no-pager

echo -e "\n===== 14. PYTHON PACKAGES ====="
if python3 -m pip --version >/dev/null 2>&1; then
    python3 -m pip list
else
    echo "Python pip belum terinstall"
fi

echo -e "\n===== 15. NODE.JS GLOBAL PACKAGES ====="
if command -v npm >/dev/null 2>&1; then
    npm list -g --depth=0
else
    echo "NPM belum terinstall"
fi

echo -e "\n===== 16. LISTENING PORTS ====="
ss -tulpn

echo -e "\n=========================================="
echo "          INVENTORY SELESAI"
echo "=========================================="
```

## **2. Memahami status service**

Ini penting karena status service berbeda dengan status startup.

| Status             | Artinya                                                               |
| ------------------ | --------------------------------------------------------------------- |
| `active (running)` | Service sedang berjalan                                               |
| `active (exited)`  | Proses service selesai, tetapi status unit masih aktif                |
| `inactive (dead)`  | Service sedang tidak berjalan                                         |
| `failed`           | Service mengalami kegagalan                                           |
| `enabled`          | Dikonfigurasi berjalan otomatis saat boot                             |
| `disabled`         | Tidak dikonfigurasi berjalan otomatis saat boot                       |
| `static`           | Tidak dapat diaktifkan secara langsung melalui mekanisme enable biasa |

Contoh: service bisa berstatus `enabled` tetapi sekarang `inactive`. Artinya service dikonfigurasi untuk startup otomatis, tetapi saat ini sedang berhenti.

## **3. Apakah semua aplikasi sudah terdeteksi?**

| Sumber instalasi        | Terdeteksi?           |
| ----------------------- | --------------------- |
| APT / DPKG              | Ya                    |
| Snap                    | Ya                    |
| Flatpak                 | Ya                    |
| Docker container        | Ya                    |
| Docker images           | Ya                    |
| Python pip              | Ya, jika pip tersedia |
| NPM global              | Ya, jika npm tersedia |
| Systemd services        | Ya                    |
| Binary instalasi manual | Tidak dijamin         |

**Catatan:** Tidak ada satu perintah Linux yang bisa menjamin seluruh aplikasi terdeteksi, terutama software yang dipasang manual di luar package manager.

Jalankan script ini. Hasilnya akan memberikan inventaris server yang jauh lebih lengkap.
