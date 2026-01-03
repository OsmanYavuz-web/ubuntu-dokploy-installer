# Dokploy Deployment Platform Kurulum Kılavuzu

Bu doküman, **Ubuntu Server 24.04** üzerinde **Dokploy** Deployment Platform kurulumu için önerilen temel yapılandırmaları içerir. Amaç; güvenli, stabil ve uzun süre bakım gerektirmeyen bir deployment sunucusu elde etmektir.

---

## 🚀 Hızlı Kurulum (Otomatik Script)

Tüm kurulum adımlarını otomatik olarak yapmak için:

```bash
# Script'i indirin
wget https://raw.githubusercontent.com/OsmanYavuz-web/ubuntu-dokploy-installer/main/dokploy-full-install.sh
# veya
curl -O https://raw.githubusercontent.com/OsmanYavuz-web/ubuntu-dokploy-installer/main/dokploy-full-install.sh

# Çalıştırma izni verin
chmod +x dokploy-full-install.sh

# Root yetkisiyle çalıştırın
sudo bash dokploy-full-install.sh
```

### Script Özellikleri

✅ **Güvenli Tekrar Çalıştırma:** Script idempotent tasarımlıdır. Tekrar çalıştırırsanız:
- Dokploy zaten kuruluysa atlanır (mevcut yapılandırma korunur)
- Diğer servisler çalışıyorsa atlanır
- Sadece eksik olanlar kurulur ve optimizasyonlar güncellenir

✅ **Kurulum İçeriği:**
- Sistem güncellemeleri
- SSH, Fail2Ban, UFW (Firewall) - Dokploy portları (22, 80, 443, 3000)
- Dinamik Swap yapılandırması (RAM'e göre 2x, min 4GB, max 8GB)
- Docker ve Docker Compose kurulumu
- Dokploy kurulumu
- Sistem optimizasyonları (limits, noatime, TCP, journald, ZRAM)
- Otomatik bakım mekanizmaları (apt autoremove, disk temizliği, sistem sağlık kontrolü)

✅ **Kurulum Süresi:** 10-15 dakika

✅ **Log Dosyası:** `/var/log/dokploy-installer.log`

---

## Manuel Kurulum (İsteğe Bağlı)

Script otomatik olarak tüm kurulumu yapar. Manuel kurulum için aşağıdaki adımları takip edebilirsiniz:

### Sistem Hazırlığı

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install wget curl openssh-server ufw fail2ban -y
sudo timedatectl set-timezone Europe/Istanbul
sudo timedatectl set-ntp true
```

### Firewall ve Güvenlik

```bash
sudo ufw allow 22/tcp comment 'SSH'
sudo ufw allow 80/tcp comment 'HTTP'
sudo ufw allow 443/tcp comment 'HTTPS'
sudo ufw allow 3000/tcp comment 'Dokploy'
sudo ufw --force enable
sudo systemctl enable --now fail2ban
```

### Swap ve Docker

```bash
# Dinamik swap (RAM x 2, min 4GB, max 8GB)
RAM_GB=$(free -g | awk '/^Mem:/{print $2}')
SWAP_SIZE=$((RAM_GB * 2))
[ $SWAP_SIZE -lt 4 ] && SWAP_SIZE=4
[ $SWAP_SIZE -gt 8 ] && SWAP_SIZE=8
sudo swapoff -a 2>/dev/null || true
sudo rm -f /swapfile || true
sudo fallocate -l ${SWAP_SIZE}G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile && sudo swapon /swapfile
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
echo 'vm.swappiness=10' | sudo tee /etc/sysctl.d/99-swappiness.conf
sudo sysctl --system

# Docker kurulumu
curl -fsSL https://get.docker.com | sudo bash
sudo apt install docker-compose-plugin -y
sudo systemctl enable --now docker
```

### Dokploy Kurulumu

```bash
curl -sSL https://dokploy.com/install.sh | sudo bash
```

Kurulum sonrası: `http://SUNUCU-IP:3000`

> **Detaylı manuel kurulum:** Script otomatik olarak sistem optimizasyonları (limits, TCP, journald, ZRAM) ve otomatik bakım mekanizmalarını (apt autoremove, disk temizliği, sistem sağlık kontrolü) yapılandırır. Detaylar için script kaynak koduna bakın.

---

## Kurulum Sonrası

1. **Dokploy Web UI:** `http://SUNUCU-IP:3000` - İlk kurulumda admin kullanıcısı oluşturun
2. **Durum Kontrolleri:**
   ```bash
   sudo ufw status verbose
   sudo fail2ban-client status
   docker ps | grep dokploy
   ```

**Temel Özellikler:** Docker container yönetimi, GitHub/GitLab entegrasyonu, Let's Encrypt SSL, database yönetimi (MySQL, PostgreSQL, MongoDB), monitoring.

> **Detaylı kullanım:** [Dokploy Resmi Dökümantasyon](https://docs.dokploy.com)

---

## 💾 Disk Büyütme (LVM)

Ubuntu sunucunuzda disk alanınızı büyüttüyseniz (örneğin bulut sağlayıcı veya sanal makine üzerinden), LVM kullanarak disk büyütme işlemini otomatik yapabilirsiniz.

**📦 Repository:** [ubuntu-disk-resize](https://github.com/OsmanYavuz-web/ubuntu-disk-resize)

> ⚠️ **Önemli:** Bu script sadece LVM (Logical Volume Manager) kullanan Ubuntu sistemler için çalışır. Disk büyütme işlemi öncesi yedek almanız önerilir.

```bash
# Script'i indirin
wget https://raw.githubusercontent.com/OsmanYavuz-web/ubuntu-disk-resize/main/disk-resize.sh
# veya
curl -O https://raw.githubusercontent.com/OsmanYavuz-web/ubuntu-disk-resize/main/disk-resize.sh

# Çalıştırma izni verin
chmod +x disk-resize.sh

# Root yetkisiyle çalıştırın
sudo bash disk-resize.sh
```

---

## 📞 Destek ve Kaynaklar

**Geliştirici:** Osman Yavuz

📧 **Email:** omnyvz.yazilim@gmail.com

**GitHub Repository:** [https://github.com/OsmanYavuz-web/ubuntu-dokploy-installer](https://github.com/OsmanYavuz-web/ubuntu-dokploy-installer)

**Dokploy Resmi Dökümantasyon:** [https://docs.dokploy.com](https://docs.dokploy.com)

---

## ⚠️ Önemli Notlar

- Dokploy port 3000'de çalışır, firewall'da açık olduğundan emin olun
- İlk kurulumda admin kullanıcısı oluşturmanız gerekir
- Docker ve Docker Compose kurulu olmalıdır
- Minimum 2GB RAM önerilir (4GB+ tercih edilir)
- Disk alanı izleme için sistem sağlık kontrolü cron job'ı aktif edilir

---

**Not**: Bu script Linux sunucular için tasarlanmıştır. Windows'ta çalışmaz.

