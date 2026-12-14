Jalankan perintah berikut di terminal Ubuntu Server. Ini untuk menginventarisasi aplikasi yang sudah terpasang.

```
echo "===== APT: APLIKASI TERINSTALL ====="
apt-mark showmanual | sort

echo -e "\n===== SNAP ====="
snap list 2>/dev/null

echo -e "\n===== DOCKER CONTAINERS ====="
sudo docker ps -a 2>/dev/null

echo -e "\n===== SERVICE YANG AKTIF ====="
systemctl list-units --type=service --state=running --no-pager

echo -e "\n===== VERSI SOFTWARE UTAMA ====="
for app in docker nginx apache2 mysql mariadb postgresql ollama php python3 node npm git; do
    command -v "$app" >/dev/null 2>&1 && echo "$app: $(command -v "$app")"
done
```

