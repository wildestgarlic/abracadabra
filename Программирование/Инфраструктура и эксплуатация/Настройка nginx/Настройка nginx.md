---
type: note
created_at: 2026-03-28
theme: Программирование
topics:
  - Программирование
  - Инфраструктура
  - Nginx
status: active
---

# Настройка Nginx

## Коротко

Базовая последовательность установки `nginx`, `certbot` и интеграции сертификатов.

```bash
sudo apt install certbot
sudo apt install nginx
sudo apt install snap
sudo apt install snapd
sudo snap install --classic certbot
sudo apt install python3-certbot-nginx
sudo certbot --nginx -d wildestgarlic.com -d mraz.wildestgarlic.com -d bluemap.wildestgarlic.com
```
